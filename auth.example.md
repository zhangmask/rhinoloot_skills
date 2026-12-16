# 洞犀 Rhinoloot 管理员凭据模板
#
# 使用方法：
#   1. 复制本文件为 auth.local.md（同目录）
#   2. 把下面两行替换成你自己的洞犀管理员账号
#   3. 保存即可，AI 发布时会自动读取
#
# 安全说明：
#   - auth.local.md 已被 .gitignore 忽略（*.local.md），不会提交到仓库
#   - 本模板文件不含真实凭据，可以提交
#   - 每位管理员在本机各存一份自己的账号；切换账号直接编辑 auth.local.md，或删除后让 AI 重新询问
#
# 字段说明：
#   email    —— 登录邮箱（管理员账号注册时使用的邮箱，登录接口按邮箱匹配，大小写不敏感）
#   password —— 登录密码（注册时要求至少 8 位）
#
# 账号要求：
#   - 必须是已注册的洞犀账号，且 user.is_admin = 1（admin_level >= 1）
#   - 普通管理员（admin_level 1）即可发布 / 删除内容；超级管理员（admin_level 2）额外可任免管理员
#   - 普通注册用户没有发布权限，投稿会进入 pending_review 等待审核

email: your-admin@example.com
password: your-password-here