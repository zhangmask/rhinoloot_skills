<div align="center">

# 🦏 洞犀 Rhinoloot

### 👉 [**rhinoloot.pages.dev**](https://rhinoloot.pages.dev/) 👈

**免费大额 Token · 高奖金赛事 · 黑客松福利，一站收录**

[🌐 打开官网](https://rhinoloot.pages.dev/) · [📝 在线投稿](https://rhinoloot.pages.dev/submit) · [📦 rhinoloot-publish 技能](./SKILL.md) · [🔑 凭据模板](./auth.example.md)

</div>

---

## rhinoloot_skills

洞犀 Rhinoloot 的 AI 技能集合。洞犀持续收录 **Claude / OpenAI / Gemini / Grok 等头部模型免费额度**，以及**高奖金、包机票、包酒店的 AI 赛事与黑客松**。

## rhinoloot-publish

一键发布到洞犀：把小红书/知乎/公众号/任意链接或文字，提炼成结构化内容，通过管理员接口自动发布到官网。

### 使用方式

直接说你想发什么：

```
我要投稿 https://www.xiaohongshu.com/explore/xxx
```

```
帮我发这条到洞犀 https://openai.com/blog/xxx
```

```
发到洞犀：[粘贴内容]
```

AI 会自动：提取信息 → 询问缺失字段（如官方来源链接）→ 展示确认卡 → 等你确认 → 发布。

发布后返回链接：`https://rhinoloot.pages.dev/content/<id>`

### 现在的投稿格式与字段填法

完整字段表、分类映射、标签白名单、`extra_data` 规则与请求示例见 [SKILL.md](./SKILL.md)；管理员账号凭据格式见 [auth.example.md](./auth.example.md)。

### 文件结构

```
SKILL.md          # Skill 定义与投稿字段规范（给 AI 看的指令）
auth.example.md   # 管理员凭据模板
README.md         # 本文件
```
