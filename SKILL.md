---
name: "rhinoloot-publish"
description: "Distill raw material (text/URL/file) into a structured post and auto-publish it to 洞犀 Rhinoloot (https://rhinoloot.pages.dev) via admin API. Invoke when user asks to 发布/发帖/发到洞犀/发条资讯/发个活动/投稿/提炼发布, or wants content published to rhinoloot.pages.dev."
---

# 洞犀一键发布（rhinoloot-publish）

官网：[https://rhinoloot.pages.dev/](https://rhinoloot.pages.dev/)
把任意素材（一段文字 / 文章链接 / 本地文件）提炼成结构化内容，通过管理员 API 自动发布到洞犀，并验证发布结果。

> 洞犀现在的投稿体系分两条路：
> 1. **网站表单投稿** `https://rhinoloot.pages.dev/submit`（需先登录；未登录会跳转 `/login?next=/submit`；任何登录用户可填；普通用户提交 → 进入 `pending_review` 审核；管理员提交 → 直接 `approved` 发布）。
> 2. **管理员 API 发布** `POST /api/admin/add`（本技能使用；需管理员 Bearer token，发布即上线，自动打 `官方` 标签）。
>
> 两条路使用同一套分类 / 标签 / `extra_data` 规则。下面《字段规范》即当前生效的提交申请格式。

## 工作流（5 步）

### 第 1 步：获取素材
- 用户直接贴文字 → 原文使用
- 给 URL → 先抓取正文再提炼
- 给本地文件路径 → 读取
- 素材缺关键事实（如活动没写截止日期）→ 标注"素材未提供"，**禁止编造**

### 第 2 步：提炼为发布 JSON 并确认
按《字段规范》生成完整 JSON，向用户展示确认卡：标题 / 分类 / 标签 / 简介 / 正文预览（前 200 字）。
用户本次或历史消息中明确说过"直接发 / 不用确认" → 跳过确认直接进入第 3 步。

### 第 3 步：鉴权
1. 读取同目录 `auth.local.md`（格式见文末）取 email / password。文件缺失或为空 → 向用户询问一次管理员账号，写入该文件再继续（该文件名匹配 `.gitignore` 的 `*.local.md` 规则，不会被提交）。询问时如果同目录存在 `auth.example.md`，提示用户可自行复制填写。
2. API 登录：
   ```powershell
   [IO.File]::WriteAllText("$env:TEMP\rh_login.json", '{"email":"<email>","password":"<password>"}')
   curl.exe -s -X POST https://rhinoloot.pages.dev/api/auth/login -H "Content-Type: application/json" --data-binary "@$env:TEMP\rh_login.json"
   ```
   成功 → 记下 `.token`（JWT，约 30 天有效），并确认响应 `user.is_admin` 为 1，否则无发布权限。登录后无需缓存 token，每次发布前重新登录即可（一次请求的开销，换来永不过期）。
3. 登录失败（改密等）→ Plan B 浏览器辅助鉴权：打开 https://rhinoloot.pages.dev/admin 让用户手动登录，完成后在页面执行 `localStorage.getItem('apifree_token')` 取 token，继续第 4 步。

### 多管理员说明
- 本技能随仓库分发，但**凭据不入库**：每位管理员在本机首次使用时，AI 会询问一次账号并写入本机 `auth.local.md`（或手动复制 `auth.example.md` 改名填写），之后免问。
- 一台机器一份凭据；多人共用一台机器时不要共用凭据文件，各自走 Plan B 浏览器辅助鉴权（登录的是谁，就以谁的身份发布）。
- 发布归属：后端会记录 `submitted_by`（发布者 id）与审计日志，谁登录就以谁的账号发布、谁担责。
- 权限差异：admin_level 1 普通管理员可发布/删除；admin_level 2 超级管理员额外可管理管理员列表。发布技能对两者等价。

### 第 4 步：发布
**PowerShell 下 JSON 一律先写入临时文件再 `--data-binary`，禁止用 -d 内联（转义必坏）。推荐 hashtable + ConvertTo-Json：**
```powershell
$body = @{
  platform        = "OpenAI"
  title           = "标题"
  main_cat        = "api"
  sub_cat         = "short"
  description     = "简介"
  content_md      = "Markdown 正文"
  source_url      = "https://官方来源链接"
  initial_source_url = "https://线索链接（可选）"
  benefit_type    = "token"
  benefit_amount  = "100万 Token"
  end_date        = "2026-12-31"
  cover_image     = "/media/img/...（可选）"
  is_llm_api      = $true
  ai_summary      = ""
  tags            = @("送 Token", "免费额度")
  extra_data      = @{ token_amount = "100万 Token"; model = "Claude Sonnet 4.5"; concurrency = "5"; rpm = "60" }
} | ConvertTo-Json -Depth 6
[IO.File]::WriteAllText("$env:TEMP\rh_pub.json", $body)
$tok = "<token>"
curl.exe -s -X POST https://rhinoloot.pages.dev/api/admin/add -H "Authorization: Bearer $tok" -H "Content-Type: application/json" --data-binary "@$env:TEMP\rh_pub.json"
```
成功响应：`{"success":true,"id":N,"message":"已发布"}`

### 第 5 步：验证与汇报
- `curl.exe -s https://rhinoloot.pages.dev/api/content/<id>` 应返回 `success:true`
- 汇报用户：标题 + 链接 https://rhinoloot.pages.dev/content/<id> + 分类 + 标签
- 发错可撤：`POST /api/admin/delete`，body `{"activity_id":N}`（同一 Bearer token）

## 提交申请格式（POST /api/admin/add body，与站内投稿表单共用）

### 完整字段表：每个字段怎么填

| 字段 | 类型 | 必填 | 怎么填 / 规则 |
|---|---|---|---|
| platform | string | ✅ 接口强校验 | 来源平台或厂商名，如 `OpenAI`、`Anthropic`、`GitHub`、`阿里云`、`Kaggle` |
| title | string | ✅ 接口强校验 | 一句话说清这条内容，信息量足、不标题党，建议 ≤50 字 |
| main_cat | string | ✅ 接口强校验 | 主分类，只能是 `api` / `events` / `products` / `news`，见下方分类映射 |
| sub_cat | string | ✅ 接口强校验 | 子分类，必须与 main_cat 匹配，见下方分类映射；拼错后端直接 400 |
| source_url | string | ✅ 内容规范（网站投稿接口强制） | 官方来源链接（官网/官方公告页），`http(s)://` 开头；`/api/admin/add` 服务端不拦，但**必须填写官方链接** |
| initial_source_url | string | | 信息初始来源（小红书/知乎/公众号/36氪等线索链接），方便追溯；没有就省略 |
| description | string | ✅ 内容规范（站内表单必填） | 100~160 字中文简介，写清「是什么 + 给什么福利 + 谁可参加/何时截止」；列表卡片只展示第一段，也是 ai_summary 的兜底。`/api/admin/add` 服务端不单独校验此字段，但不能空着发布 |
| benefit_amount | string | | 福利/亮点的一句话量化值，如 `"100万 Token"`、`"$5 额度"`、`"冠军 ¥10万"`、`"包机票+酒店"` |
| benefit_type | string | | 福利类型：`api` 且 `short` → `token`；`api` 且 `long` → `credit`；其余板块（events/products/news）→ `free_tier`（投稿表单与后台表单按此自动映射） |
| end_date | string | | 截止日期 `YYYY-MM-DD`（自动截取前 10 位）；长期有效或未说明则省略，**禁止编造** |
| content_md | string | 建议填写 | Markdown 正文，≤50000 字（超长会被截断）。支持标题/粗斜体/列表/引用/行内代码/代码块/表格/删除线/链接/图片；站内链接写 `/content/<id>`，本站图片 `/media/...` 可直接渲染 |
| cover_image | string | | 封面图地址。先调用 `/api/upload` 上传得到 `/media/img/...`，或直接填可公开访问的图片 URL；影响列表卡片与社交分享预览 |
| is_llm_api | boolean | | `api` 板块且为 LLM API 时传 `true`，其余省略或 `false` |
| ai_summary | string | | 面向 AI 爬虫/GEO 的摘要；不填则自动取 `description` 前 160 字。推荐格式见下方 |
| tags | string[] | | 官方标签，**只能从全站白名单选**（下表按板块列出建议搭配），后端会静默丢弃白名单外的标签；去重后最多保留 8 个，建议选 1~4 个最贴切的。服务端会自动在最前面加上 `官方` |
| extra_data | object | 按分类 | 结构化扩展字段，只接受白名单键（见下方 `extra_data` 规则），未知键会被静默丢弃 |
| quota_amount | string/number | | 仅参与「大额算力补贴」校验识别，**不会单独入库** |

> 管理员接口发布后服务端固定写入：`source='official'`、`status='approved'`、`confidence=1.0`、`submitted_by=当前管理员`、`tags` 前自动加 `官方,`、`is_time_limited = (sub_cat === 'short')`、`collected_at=当前时间`，并写入管理员审计日志。
> `/api/admin/add` 服务端实际强校验只有：`platform`、`title` 必填；`main_cat`/`sub_cat` 命中下方映射；`tags` 白名单过滤；`events` 的 `大额算力补贴` 金额校验；`content_md` 截断 50000 字；`extra_data` 白名单清洗。**其余字段（如 description、source_url、content_md 内容质量、api/short 四项参数）不会在 `/api/admin/add` 报错，但本技能要求按规范填全再发布。**
> `api/short` 四项 `extra_data.model`、`extra_data.token_amount`、`extra_data.concurrency`、`extra_data.rpm`：网站投稿接口 `/api/activities/submit` 和管理后台/投稿表单会强制拦截（缺任意一项 400 或表单报错）；**`/api/admin/add` 服务端不校验这四项，调用它发布时必须自己填全**。
> `api/long` 的 `extra_data.benefit_note`：后台/投稿表单要求填写；两个服务端接口均不做强制校验，请自觉填全。
> 普通用户通过网站 `/submit` 投稿时：服务端强制 `source_url` 为 http(s) 链接；非管理员提交状态为 `pending_review`、`source='ugc'`、`confidence=0.5`；管理员通过该接口提交同样直接发布。

### 分类映射（当前生效）

| main_cat | 板块 | 允许的 sub_cat |
|---|---|---|
| api | API 福利 | `long` 长期福利 / `short` 限时福利 |
| events | 赛事 | `hackathon` 黑客松 / `contest` 创赛 / `algorithm` 算法赛事 / `aigc` AIGC 赛事 / `other` 其他赛事 |
| products | 产品推荐 | `featured` 精品推荐 / `hot` 热门工具 |
| news | 科技资讯 | `release` 产品与模型发布 / `industry` 行业动态 |

判定原则：送额度/免费 API/限时 Token → `api`；有赛程/奖金/报名的比赛或黑客松 → `events`；产品或工具收录 → `products`；模型发布/行业新闻/融资 → `news`。两可时在确认卡给用户二选一。注意：当前分类体系没有 `cases`，教程/实战内容不要投递。

### 标签白名单（按板块建议搭配，全站共享一套白名单）

`events`：
`有奖金`、`免费参赛`、`学生可参赛`、`团队参赛`、`线上举办`、`线下举办`、`国际赛事`、`国内赛事`、`提供算力`、`新手友好`、`就业机会`、`包机票`、`包酒店`、`大额算力补贴`、`大厂赞助`、`报名送额度`、`送 Token`、`免费额度`

`products`：
`免费`、`开源`、`图像生成`、`视频生成`、`语音合成`、`多模态`、`Agent`、`RAG`、`微调`、`代码助手`、`浏览器插件`、`桌面应用`、`移动端`、`国产`、`云服务`、`建站托管`、`数据库`、`开发者工具`

`api`：
`送 Token`、`免费额度`、`无需绑卡`、`新用户专享`、`学生认证`、`企业专享`、`开源模型`、`国产模型`、`国际模型`

> 福利优势标签校验：`events` 使用 `大额算力补贴` 标签时，正文/额度/描述/`extra_data` 中必须写明算力补贴金额且折合不低于 **$20（约 ¥144）**（汇率按 $1≈¥7.2 折算；支持写「算力/GPU/显卡 + 金额 + 美元/美金/RMB/¥」的表述），否则 400「『大额算力补贴』需在描述/额度中写明算力补贴金额，且不低于 20 美元（约 ¥144）」。

### ai_summary 推荐格式（供 AI 爬虫 GEO 摘要）

`标题：<title>；分类：<板块>/<子类中文名>；平台：<platform>；来源：<source_url>；标签：官方、<tags>；要点：<2~3 个核心事实>`

### extra_data 规则

白名单键（其余键会被丢弃）：

**events / api 通用（参与与使用）**
- `eligibility`：string，官方参与条件，按官方原文填（如仅限在校学生 / 仅限初创企业 / 需中国大陆手机号）
- `eligible_regions`：string[] 或逗号/空格分隔字符串，只有官方明确列出时才填；取值为 ISO 两位国家码（`CN`、`US`…）或 `GLOBAL`，最多 30 个
- `claim_steps`：string[]（每行一步，最多 10 步，每步 ≤500 字），写领取/报名步骤；数组或按行分隔字符串都接受
- `usage_note`：string，≤1800 字，写「怎么用」（入口、适用工具、注意事项）
- `sponsor`：string，≤120 字，仅管理员接口可用（赞助商/合作方）

**events 专属**
- `reg_start`、`reg_end`、`event_start`、`event_end`：时间，建议 `YYYY-MM-DD` 或带时间的 ISO 字符串，按官方原文
- `organizer`：主要主办方
- `prize_pool`：奖金规模（如 `$100,000`、`¥10万`）
- `prize_detail`：奖项细则（冠亚季军/赛道奖等）
- `custom_periods`：多阶段时间线数组 `[{ "name": "初赛", "start": "2026-01-01", "end": "2026-02-01" }]`，最多 10 项，name ≤50 字、start/end ≤30 字
- `custom_tags`：自定义标签 string[]，最多 5 个、每个 ≤20 字；**不参与站内检索**，仅作展示补充

**api 专属**
- `api/short` **必填**：`token_amount`（赠送 Token 数量）、`model`（模型名称）、`concurrency`（并发数）、`rpm`（每分钟请求限制）；可选 `duration_note`（有效期/时长说明）
- `api/long` **必填**：`benefit_note`（福利说明）

素材没给的字段直接省略，**禁止编造**。

---

## 图片上传（可选）

本地图片先上传换 URL，再用于 `cover_image` 或插入 `content_md`：
```powershell
curl.exe -s -X POST https://rhinoloot.pages.dev/api/upload -H "Authorization: Bearer $tok" -H "Content-Type: image/png" --data-binary "@C:\path\img.png"
# → {"success":true,"url":"/media/img/<uid>/<key>.png"}
```
限制：≤1MB（超限 400「图片必须压缩到 1MB 以内」），支持 `image/png`、`image/jpeg`、`image/webp`、`image/gif`（其余按 jpg 处理扩展名）。在线图片可直接贴原 URL。

## 常用接口一览

| 接口 | 方法 | 说明 |
|---|---|---|
| `/api/auth/login` | POST | body `{email, password}` → 返回 `token` 与 `user.is_admin` |
| `/api/admin/add` | POST | 管理员发布，Bearer token；body 见上表 |
| `/api/activities/submit` | POST | 网站 `/submit` 表单使用的用户投稿接口；管理员调用同样直接发布 |
| `/api/upload` | POST | 上传图片（原始二进制 body + `Content-Type: image/*`），≤1MB |
| `/api/content/<id>` | GET | 查看已发布内容，验证发布结果 |
| `/api/admin/delete` | POST | body `{activity_id}`，彻底删除内容并记日志 |

## 常见错误

| 响应 | 原因 → 处理 |
|---|---|
| 401 未登录 / 邮箱或密码错误 | token 失效或凭据错误 → 回第 3 步重新登录 |
| 403 无权限 | 账号非管理员（`is_admin` 不为 1）→ 换管理员账号 |
| 400 平台和标题必填 | `platform` 或 `title` 遗漏 |
| 400 请选择正确的分类 | `main_cat`/`sub_cat` 拼错或不在当前映射内 → 对照分类映射表 |
| 400 短期活动必须写明模型名称和赠送 Token 数量 | 仅网站投稿接口 `/api/activities/submit` 会报：`api/short` 缺 `extra_data.model` 或 `token_amount` |
| 400 短期活动必须填写并发数与每分钟请求限制（RPM） | 仅网站投稿接口 `/api/activities/submit` 会报：`api/short` 缺 `extra_data.concurrency` 或 `rpm` |
| 400 必须填写信息来源链接（官方来源，http/https） | 网站投稿时 `source_url` 为空或不是 http(s) |
| 400 「大额算力补贴」需在描述/额度中写明算力补贴金额… | 写了该标签但正文没写 ≥$20/¥144 的算力金额，或表述无法识别 |
| 发布后标签消失/缺少 | 用了白名单外的词，或超过 8 个被截断 → 只从白名单选 1~4 个 |

## auth.local.md 格式

```markdown
email: someone@example.com
password: xxxxxx
```
首次使用可复制同目录 `auth.example.md` 为 `auth.local.md` 后填写。`email` 必须是管理员账号的登录邮箱。