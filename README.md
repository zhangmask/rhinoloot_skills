<div align="center">

# 🦏 洞犀 Rhinoloot

### 👉 [**rhinoloot.pages.dev**](https://rhinoloot.pages.dev/) 👈

**免费大额 Token · 高奖金赛事 · 黑客松福利，一站收录**

[🌐 打开官网](https://rhinoloot.pages.dev/) · [📝 在线投稿](https://rhinoloot.pages.dev/submit) · [📦 rhinoloot-publish 投稿指南](./SKILL.md)

</div>

---

## rhinoloot_skills

洞犀 Rhinoloot 的 AI 技能集合。洞犀持续收录 **Claude / OpenAI / Gemini / Grok 等头部模型免费额度**，以及**高奖金、包机票、包酒店的 AI 赛事与黑客松**。

## rhinoloot-publish

给用户 AI 看的洞犀网站投稿指南：说明 `/submit` 投稿入口、分类选择、每个字段怎么填、缺失信息怎么处理、封面图和海报怎么交。

## rhinoloot-collect

长期活动线索采集策略：从国际大厂、开发者社区和 Luma 发现科技活动，逐场核验来源、资格、费用、时效与重复项，再交给 [投稿指南](./SKILL.md)。详见 [COLLECTION.md](./COLLECTION.md)。

## 怎么用（任意 AI 通用）

**不依赖任何特定客户端，不需要装插件，也不用重启什么软件。** `SKILL.md` 就是一份普通的 Markdown 指令文件，交给任意 AI 助手即可（ChatGPT、Claude、Gemini、豆包、Kimi、DeepSeek、Cursor、Claude Code 等，都行）：

1. 把本仓库链接或 [SKILL.md](./SKILL.md) 全文发给你的 AI；
2. 直接说你想投什么：

```
我要投稿 https://www.xiaohongshu.com/explore/xxx
```

```
帮我发这条到洞犀 https://openai.com/blog/xxx
```

```
发到洞犀：[粘贴内容]
```

如果你的 AI 支持 skills / 自定义指令 / 规则文件，把 `SKILL.md` 原样放进它对应的目录里也可以（目录位置以该工具的文档为准）。

AI 会自动：提取信息 → 按投稿格式整理 → 追问缺失字段（如官方来源链接）→ 给用户确认 → 引导/在登录后的 `/submit` 表单填写提交。

### 现在的投稿格式与字段填法

完整字段表、分类映射、标签白名单、缺失信息处理规则、封面/海报图片要求见 [SKILL.md](./SKILL.md)。

### 文件结构

```
SKILL.md          # 洞犀网站投稿格式指南（给 AI 看的指令，任意 AI 通用）
COLLECTION.md     # 国际科技活动长期收集与核验策略
README.md         # 本文件
```