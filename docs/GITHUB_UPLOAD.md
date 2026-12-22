# GitHub 上传说明

## 发布前
- 建议先使用公司批准的私有仓库，并确认业务 SQL、公司资源域名允许上传。
- 本包移除了原硬编码数据库地址、账号和密码；原输入脚本不要一起上传。
- 不上传 .env、真实订单数据、Excel 导出、日志、带敏感信息的截图。
- .gitignore 仅避免新增跟踪，不会清除已经进入 Git 历史的秘密。
- 如果原凭据曾被提交或公开，先轮换凭据，再按 GitHub 官方指引清理历史。
- 本地语法检查不等于可运行验收；需要授权环境测试。

## Git 上传
解压压缩包后，在包含 README.md 的项目根目录运行以下命令。
先在 GitHub 创建空仓库，避免预先生成 README、许可证等造成首次合并冲突。

```bash
git init
git add .
git diff --cached --stat
git diff --cached
# 检查没有真实连接信息或业务数据后再继续
git commit -m "Initial dashboard project"
git branch -M main
git remote add origin <YOUR_REPOSITORY_URL>
git push -u origin main
```

必须替换占位仓库地址；身份认证按公司及 GitHub 账号规则配置。
也可以上传解压后的项目内容，但不要仅上传 ZIP 作为项目源码。
隐藏文件 .gitignore 与 .env.example 需一并保留。

官方参考：
- https://docs.github.com/en/get-started/importing-your-projects-to-github/importing-source-code-to-github/adding-locally-hosted-code-to-github
- https://docs.github.com/en/get-started/learning-to-code/storing-your-secrets-safely
