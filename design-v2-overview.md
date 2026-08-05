# 词砖（czuan）重启总体设计

> 重启日期：2026-08-05
> 需求基线：[`legacy-features-distillation.md`](./legacy-features-distillation.md)
> 历史参考：[`archive/`](./archive/)（旧计划中的想法在设计中标注引用）

## 1. 产品定位

**个人优先的 AI 单词录入工具**。

- 第一服务对象：作者本人。怎么爽怎么来，快速做出能用的东西，功能慢慢长
- 核心闭环：**AI 主导录入 + 人工审核**——AI 负责拆词素、生成讲解、标注派生词；人只做确认
- 学习/复习是后期扩展方向，不是第一形态（旧 archive 中的复习表设计仅作远期参考）

## 2. 技术选型

参照 `~/work/ild-file` 的成熟选型：

| 层 | 技术 | 说明 |
|---|---|---|
| 仓库结构 | pnpm monorepo | `apps/` 多应用 + `packages/` 共享包 + `docs/`（git 子模块） |
| 前端·用户前台 | Vue 3 + TypeScript + Tailwind CSS + Pinia | 单页应用（非 Nuxt，个人工具无需 SSR） |
| 前端·管理后台 | Vben Admin | 直接复用 ild-file 的 vben 模板 |
| 后端 | Spring Boot 3 + Java 17 + MyBatis-Plus + MySQL + Redis | 参考 ild-file 的 RuoYi-Vue-Plus 骨架 |
| AI | Spring AI 1.x GA | OpenAI 兼容协议接入各家模型（DeepSeek 等，archive 短期计划遗留意愿） |
| 认证 | Sa-Token | 替代旧版自造 JWT 拦截器 |
| 对象存储 | 阿里云 OSS | 沿用旧设计：词典 JSON / 音频 / AI 讲解 md |
| 词典数据源 | 百度词典 API | 沿用旧设计的解析规格 |

## 3. 仓库结构

```
czuan/
├── apps/
│   ├── server/        # Spring Boot 后端
│   └── web/           # Vue3 前端（录入 + 审核 + 浏览 + 管理，唯一前端）
├── packages/          # 前后端共享（类型定义、常量等，按需）
├── docs/              # 本文档库（git 子模块：czuan-dev-doc）
├── deploy/            # docker-compose 等部署配置（后置）
├── package.json
└── pnpm-workspace.yaml
```

> **前端决策（2026-08-06）**：个人工具只有一个用户，不拆 web/admin 两个前端。录入、AI 草稿审核、浏览、以及未来的用户/数据管理，全部在同一个 `web` 中完成。原计划的 Vben 管理后台取消。

## 4. 核心设计决策（相对旧版的变更）

| # | 旧版 | 新版 | 理由 |
|---|---|---|---|
| 1 | 人工逐字段录入单词 | **AI 主导录入**：给一个单词，AI 自动产出词素拆解、翻译分组、派生词、讲解，人工审核后入库 | 重启的核心动机 |
| 2 | 雪花 ID 为 Integer（约 8.5 年溢出） | Long 型雪花 ID | 旧已知问题 #6 |
| 3 | 多表写入无事务 | 录入流程全事务 | 旧已知问题 #1 |
| 4 | words 表 6 个冗余 JSON 字段 | 取消冗余，正规关联表 + 查询时 JOIN/缓存 | 旧设计维护成本高且有 bug（#2 #3） |
| 5 | 自造 JWT + 密码摘要签名 | Sa-Token | 旧已知问题 #5，且不重复造轮子 |
| 6 | 权限位掩码 | 保留位掩码模型（够用且简单），权限项按需裁剪 | 个人工具，权限从简 |
| 7 | AI 讲解 prompt（百度 JSON → md） | **完整继承**（蒸馏文档 §2.3） | 旧版最有价值的资产 |
| 8 | 百度词典解析规格 | **完整继承**（蒸馏文档 §2.2） | 已验证可用 |
| 9 | AI 讲解直接信任前端 URL（SSRF 风险） | 只允许内部生成的 OSS key，校验前缀 | 旧已知问题 #9 |
| 10 | 查询能力仅 1 个接口 | 单词/翻译/词素全套分页+模糊+连查（archive develop-plan 遗留意愿） | 旧版最大短板 |

## 5. 数据模型（v2 草案）

继承旧版核心概念：**翻译全局共享、词素独立建档、is_alone、superordinate 上义词、count 引用计数**。

```
users            # 用户（Sa-Token 体系）
words            # 单词主表（去掉 6 个冗余 JSON 字段）
translations     # 翻译（全局共享）
part_speech      # 词性
roots / prefixes / suffixes   # 词素三表
word_translation / word_root / word_prefix / word_suffix   # 关系表
root_translation / prefix_translation / suffix_translation # 词素-翻译表
derivative_words # 单词派生关系（archive 中已设计未实现，v2 启用）
baidu_dict_cache # 词典缓存索引（修正旧版 dist 拼写）
ai_word_explain  # AI 讲解索引
ai_draft         # 【新增】AI 录入草稿：AI 产出待人工审核的数据
```

**新增 `ai_draft` 表**是"AI 主导 + 人工审核"模式的关键：

- AI 产出的完整录入数据（词素拆解、翻译分组、派生词标注、讲解）先落草稿表
- 人工在 web 端逐条审核：接受 / 修改 / 拒绝
- 接受后才正式写入 words 及各关联表（一个事务内完成）

## 6. AI 能力规划

| 能力 | 优先级 | 说明 |
|---|---|---|
| AI 录入单词（词素拆解 + 翻译 + 讲解一次产出） | P0 | 核心闭环 |
| 讲解 prompt 继承旧版 | P0 | 蒸馏文档 §2.3 |
| AI 标注派生词 / 上义词 / 来源单词 | P1 | archive develop-plan 第 11 条 |
| 局部重生成（XML 标签分块，选中重生成） | P2 | archive develop-plan 第 12 条 |
| RAG 讲解增强 | P3 | archive develop-plan 第 10 条 |
| 文档批量导入 + 词频统计 | P3 | archive develop-plan 第 1-3 条，需新表 |

## 7. 里程碑

### M1 · 最小闭环（能录入一个单词）
- [ ] 按 ild-file 骨架初始化 monorepo（server + web）
- [ ] 数据库 v2 建表
- [ ] 百度词典接入（继承解析规格）+ OSS 存储
- [ ] AI 录入闭环：输入单词 → AI 产出草稿 → 人工审核 → 入库
- [ ] 单词详情页（展示讲解 md / 音频 / 词素）

### M2 · 数据管理
- [ ] 单词/翻译/词素 分页 + 模糊查询接口
- [ ] web 端表格页 + 手工录入/编辑表单（兜底，AI 不可用时人工录入）
- [ ] 派生词关系维护

### M3 · 数据与系统管理（并入 web）
- [ ] 在 web 中提供用户/权限/词典缓存/OSS 内容管理页（不再单独建 admin）

### M4 · 进阶 AI（按需）
- [ ] 局部重生成 / RAG / 文档批量导入

> 复习系统、留言板等学习平台功能不在当前路线图内，需要时再议。

## 8. 遗留问题规避清单

重写时逐条核对蒸馏文档 §5 的 11 条已知问题，确保不复现。
