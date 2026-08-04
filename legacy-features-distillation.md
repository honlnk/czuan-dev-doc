# 词砖（czuan）功能规格蒸馏文档

> 本文档从遗留项目 [czuan-enter-words-server](https://github.com/honlnk/czuan-enter-words-server)（Spring Boot 单体应用，开发至 2025-06 中止）完整蒸馏而来。
> 目的：项目重启时**不沿用旧代码**，但完整保留其功能规格、领域模型与业务流程，作为重写的需求基线。
>
> - 整理日期：2026-08-04
> - 旧项目技术栈：Spring Boot 3.3.4 / Java 17 / MyBatis / MySQL / Redis / Spring AI Alibaba (M3.2) / 阿里云 OSS / 百度词典 API

---

## 1. 产品定位

一个**英语单词录入与知识管理后端**，核心能力：

1. 从百度词典 API 拉取单词数据（翻译、音标、词形变化、发音），自动解析入库
2. 用 AI（大模型）把词典 JSON 讲解成易读的 Markdown 辅助记忆文章
3. 人工维护单词的词根/前缀/后缀（词素）及单词之间的关系网络
4. 多用户协作，带权限位控制

---

## 2. 功能模块清单

### 2.1 用户与权限系统

**登录认证**

- 账号 + 密码登录；密码使用国密 **SM3** 摘要存储
- 登录时可选"自动登录"档位：`NO`（6 小时）/ `WEEK`（7 天）/ `MONTH`（30 天）/ `YEAR`（365 天），决定 token 有效期
- 颁发 **JWT**，payload 含用户 id（audience）和权限快照（`powerValue` claim）
- 旧实现的签名密钥 = 用户密码摘要（改密码即全部 token 失效，可视为特性）

**权限模型（位掩码）**

- `power` 表每行代表一个权限位，value 为 2 的幂（1, 2, 4, 8...）
- 用户表 `power` 字段存所有权限位 OR 合成值，位与判定
- 预置权限位（名称由配置注入）：

| 权限 | 说明 |
|---|---|
| GET | 读取单词 |
| ADD | 添加单词 |
| UPDATE | 修改单词 |
| DELETE | 删除单词 |
| COMMENT | 评论/审核 |
| TEST | 测试相关 |
| MANAGE_USERS | 管理用户 |

- 权限名→值的映射缓存于 Redis

**用户管理**

- 新增用户（管理员操作，可指定权限列表）
- 按账号查用户、分页/条件查询用户列表
- 修改用户权限（root 管理员不可被修改）

**接口拦截规则**（旧实现）

- 除 `/api/user/login` 外全部需要 JWT
- `/api/user/**` 需要 MANAGE_USERS；`/api/add/**` 需要 GET + ADD 双权限
- `/api/get/**`、`/api/dict/**` 只校验登录

### 2.2 词典集成（百度）

**调用流程**

1. 从 `baidu_serve_info` 表按服务名读取 API 配置（apiKey / secretKey / accessToken / apiUrl）
2. accessToken 缺失时走 OAuth client_credentials 自动获取并回写；遇到 token 失效错误码（110/111）自动刷新重试一次
3. POST 百度词典 API，入参 `{q, from=en, to=zh, termIds}`

**返回数据解析**（这是旧项目最有价值的业务逻辑之一）

百度返回的 `trans_result[].dict` 是字符串内嵌 JSON，解析后提取：

- **word**：优先取 `word_result.edict.src`，否则 `trans_result.src`
- **baseTranslation**：优先取 `word_result.common.text`，否则 `trans_result.dst`
- **symbols[]**（来自 `simple_means.symbols`）：
  - 音标：`ph_am`（美式）/ `ph_en`（英式）
  - 翻译分组：`parts[].part`（词性简称）→ `means[]`（翻译列表）；词性为空归 `"null."`
  - **自动建档**：每个 (词性, 翻译) 对，查 `part_speech` 表拿词性 id（不存在则自动新建词性），再幂等写入 `translations` 表
- **exchange**：词形变化/派生词，整对象转 `Map<String, List<String>>`

**持久化策略（OSS + DB 双层）**

| 存储 | 内容 | 路径/表 |
|---|---|---|
| OSS | 完整词典 JSON | `dict/json/baidu/{word}--{uuid}.json` |
| OSS | 中文发音 mp3 | `dict/audio/baidu/{word}--zh--{uuid}.mp3` |
| OSS | 英文发音 mp3 | `dict/audio/baidu/{word}--en--{uuid}.mp3` |
| DB `baidu_dist` | word、baseTranslation、3 个 OSS URL | 供快速查询 |

**缓存查询接口**

- `isExist(word, isBlur)`：先查 `baidu_dist`（支持精确/模糊），命中后从 OSS 拉回完整 JSON 重新解析返回
- 副作用：查询时也会把翻译幂等落库

### 2.3 AI 讲解

**流程**（流式 SSE）：

1. 前端传入词典 JSON 的 OSS 地址
2. 后端从 OSS 拉取 JSON，喂给大模型（旧版用通义千问 qwen-turbo）
3. 流式返回讲解文本，结束后拼接完整结果
4. 完整 Markdown 上传 OSS（`dict/markdown/ai-explain/{word}--{uuid}.md`），URL 和单词落 `ai_word_explain` 表
5. 提供 `exist(word)` 查询某单词是否已有讲解

**AI 的角色设定**（旧 prompt 的精华，重写时直接继承）：

> 单词辅助记忆助手。输入是词典 API 返回的 JSON，输出是 Markdown 格式的讲解文章，要求：
> 1. 解读 `tr_group`（tr=解释，pos=词性）
> 2. 对每组英文解释用中文再解释一遍
> 3. 开头用一句话综合概括这个单词的核心含义（如 "on 描述的是一事物于另一事物'上面'且紧贴的位置关系"）
> 4. 翻译每个例句，并讲解该单词在句中的作用
> 5. 解释 `simple_means.from`（单词来源/考试出现场景），放在文章前部
> 6. 忽略 JSON 中的直接翻译（系统已另行处理）
> 7. 解释 `exchange` 中的变形词与本词的关系
>
> 输出模板：`## 关于单词 "X" 的解释` → `### 来源解释` → `### 概况` → `### 详细解释`（编号列出：词性/解释/例句/相似词）→ `### 单词变形式`

### 2.4 单词录入

**添加单词 `PUT /add/word`**

入参：`{word, baseTranslation, usSymbol, enSymbol, explain, sense, superordinateId, translationIdList, rootsIdList, prefixesIdList, suffixesIdList, dictDataJsonUrl, aiExplainMdUrl, enAudioUrl, zhAudioUrl}`

写入顺序：

1. 预处理冗余 JSON 字段（见 §3 数据模型的冗余设计）
2. 插入 `words` 主表
3. 循环写关系中间表：`word_translation`、`word_root`/`word_prefix`/`word_suffix`，同时把被引用词素的 `count +1`

**添加翻译**

- 单个 `PUT /add/translation`：{translation, partId} → 返回新 id
- 批量 `PUT /add/translation/all`：**幂等去重**——已存在的直接返回旧 id，不存在的插入后返回新 id；返回值按词性简称分组

**添加词素 `PUT /add/morphemes?type=ROOT|PREFIX|SUFFIX`**

- 插入 `roots`/`prefixes`/`suffixes` 表 + 对应 `*_translation` 中间表
- 若带 `formId`（来源单词 id），把该单词标记为"非独立词"（`is_alone = 0`）

**补建关系 `PUT /add/relation?type=...`**

七种关系类型：

| 类型 | 动作 |
|---|---|
| WORD_TO_ROOT / PREFIX / SUFFIX | 插中间表 + 词素 count+1 + 更新 words 表冗余 JSON |
| WORD_TO_TRANSLATION | 插中间表 + 重新分组更新 translations_id_list JSON |
| ROOT/PREFIX/SUFFIX_TO_TRANSLATION | 仅插词素-翻译中间表 |

### 2.5 查询

- `GET /get/translationOfText?text=xxx`：对 `translations` 表做 LIKE 模糊搜索（输入中文片段 → 找已有翻译及其词性），用于前端自动补全

> ⚠️ 注意：旧项目的查询能力很弱，只有这一个接口。重写时这是重点扩充方向。

---

## 3. 数据模型

### 3.1 实体表

| 表 | 关键字段 | 说明 |
|---|---|---|
| `users` | id, account, uname, password(SM3), mail, power | 用户 |
| `power` | id, name, value(2的幂), cn_name | 权限位定义 |
| `words` | id, word, base_translation, us/en_symbol, explain, sense, is_alone, superordinate_id, dict_data_json_url, ai_explain_md_url, en/zh_audio_url, + 6 个冗余 JSON 字段 | 单词主表 |
| `translations` | id, translation, part_id | 翻译（全局共享，不专属某个单词） |
| `part_speech` | id, name(动词), simple(v.), explain, simple_explain | 词性表 |
| `roots` / `prefixes` / `suffixes` | id, root/prefix/suffix, explain, from_word_id, count | 词素三表（同构），count=被引用次数 |
| `baidu_dist` | id, word, base_translation, data_oss_url, zh/en_audio_oss_url | 百度词典缓存索引 |
| `baidu_serve_info` | id, api_key, secret_key, access_token, name, api_url | 第三方服务配置 |
| `ai_word_explain` | id, word, data_oss_url | AI 讲解索引 |

所有业务表带审计字段：`created_at / updated_at / created_by / update_by`。

### 3.2 关系中间表（7 张，均为两列）

`word_translation`、`word_root`、`word_prefix`、`word_suffix`、`root_translation`、`prefix_translation`、`suffix_translation`

### 3.3 words 表的冗余 JSON 设计（为减少 JOIN）

| 字段 | 结构 | 示例 |
|---|---|---|
| `translations_id_list` | `{partId: [translationId...]}` | `{"1":[101,102],"2":[103]}` |
| `roots_id_list` 等 3 个 | `[id...]` | `[1,2,3]` |
| `roots_translations_id_list` 等 3 个 | `{morphemeId: [translationId...]}` | `{"11":[201,202]}` |

> 重写评估：这套冗余设计维护成本高（补建关系时要回写 JSON），且旧代码在这里有 bug。重写时建议评估是否用正规 JOIN + 缓存替代。

### 3.4 关键设计概念

- **翻译全局共享**：`translations` 不绑定单词，多个单词可引用同一翻译（如 "make" 和 "produce" 共享"制造"）
- **词素独立建档**：词根/前缀/后缀是一等公民，有自己的解释和翻译，可追溯到来源单词（from_word_id）
- **is_alone 标记**：没有任何词素派生关系的单词为"独立词"（1），反之为 0
- **superordinate_id**：上义词（如 "apple" 的上义是 "fruit"），构成语义层级
- **count 引用计数**：词素被多少单词引用，可用于热门词素排序

---

## 4. 基础设施

| 设施 | 用途 |
|---|---|
| 雪花算法 ID | 自研简化版：秒级时间戳(28位) + 3位序列(0-7)，生成 Integer；起点时间可配置；最后时间戳持久化 Redis 防回拨 |
| Redis 缓存 | 权限名→值、词性简称↔id、用户登录缓存、雪花时间戳 |
| JWT 拦截器 | 验签 + 把用户放入 ThreadLocal（UserContextHolder） |
| 统一返回 | `Result{code, msg, data}` / `PageResult{total, list}` |
| 全局异常处理 | CustomException → Result.error |
| 统一前缀 | 所有接口 `/api` 前缀 |

---

## 5. 旧实现已知问题清单（重写时规避）

| # | 问题 | 位置 |
|---|---|---|
| 1 | 多表写入无 `@Transactional`，无原子性 | AddServiceImpl 全部写方法 |
| 2 | 3 个 update SQL 末尾多 `)`，运行必错 | UpdateWordRelationMapper |
| 3 | 批量去重用两个独立 IN 笛卡尔匹配，非 (translation, part_id) 元组匹配 | getTranslationInfoOfList |
| 4 | 遍历 Redis 结果遇 null 即 break，后续命中项被丢弃 | BitmaskUtil.getValuesByNames |
| 5 | 权限取 token 内快照，权限变更后旧 token 仍带旧权限；token 解析失败抛 NPE | PowerInterceptor |
| 6 | 雪花 ID 是 Integer，28 位秒级时间戳约 8.5 年溢出 | SnowflakeIdUtil |
| 7 | 表名拼写 `baidu_dist`（应为 dict）；字段 `formId`（应为 fromId）全项目沿用 | 全项目 |
| 8 | 词性缓存读错 key（SIMPLE_TO_ID 与 ID_TO_SIMPLE 混用） | GetPartSpeechSIModule |
| 9 | AI 接口直接信任前端传入的 URL 去 OSS 拉文件，有 SSRF 风险 | AiController.chatStream |
| 10 | AI 依赖是 milestone 版（spring-ai-alibaba M3.2），与 GA 版 API 不兼容 | pom.xml |
| 11 | 配置文件中曾引用真实密钥（dashscope api-key 等），需确认 git 历史无泄露 | application*.properties |

---

## 6. 重写时的继承清单

**直接继承（业务资产）**：

- ✅ AI 讲解的 prompt 设计（§2.3）
- ✅ 百度词典返回 JSON 的解析规格（§2.2）
- ✅ 领域模型：单词 / 翻译 / 词性 / 词素 / 关系网络（§3）
- ✅ 翻译全局共享、词素独立建档、is_alone、superordinate 等核心概念
- ✅ 权限位掩码模型（可简化）

**重新设计（技术债）**：

- 🔄 查询能力（旧版只有 1 个查询接口，远不够）
- 🔄 冗余 JSON 字段 vs 正规关联查询
- 🔄 雪花 ID → Long 或用现成方案
- 🔄 AI 层基于 Spring AI 1.0 GA（或其他现代链路）重写
- 🔄 事务完整性
- 🔄 现代化技术栈选型（不受旧栈约束）
