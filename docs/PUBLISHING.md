# GitHub 发布检查清单

[返回项目首页](../README.md)

## 重要：不要直接上传原脚本

当前本地 v14 包含硬编码用户名与密码，并内嵌环境专用 SQL、连接默认值和企业字体地址。只删除密码或只增加 `.gitignore` 不足以保证安全发布。

建议首先建立私有草稿仓库，完成审查后再决定是否公开。私有仓库也不应保存真实凭据。

## 1. 发布授权

- [ ] 确认代码及文档的权利人允许分发。
- [ ] 确认 SQL、库表名、位置编码、业务规则和库存口径可以公开；否则替换为经批准的通用接口，或仅公开文档。
- [ ] 确认截图、品牌名称、字体及外部资源使用和再分发权限。
- [ ] 明确项目为非官方工具，不擅自宣称企业背书。
- [ ] 由维护者 / 权利人决定许可证；本包没有授权代替权利人添加 MIT 等许可证。

## 2. 源码脱敏

- [ ] 不复制原脚本到公开暂存区。
- [ ] 将 USER / PASSWORD 改为读取环境变量，删除明文默认值。
- [ ] 删除 Host / Service 的内网默认值。
- [ ] 审查 SQL、字体地址、错误提示及注释中的内部信息。
- [ ] 原 SQL 若不能公开，不要用无授权数据填补；明确公开版本暂不可运行或提供经批准适配层。
- [ ] 改造后在授权环境验证连接、口径、页面、导出和后台分析。
- [ ] 发布脚本可改名为 `dashboard.py`，同步入口文档。

`.env.example` 只包含虚拟占位值。不要把真实配置填回这个示例文件。

## 3. 运行产物与截图

- [ ] 排除 SQLite、Excel、日志、缓存、备份和实际 `.env`。
- [ ] 不上传现有业务截图；使用合成数据或经过批准的脱敏截图。
- [ ] 检查截图的地址栏、账号、货号、位置、数值、任务负责人及系统通知。
- [ ] 文档与提交说明中没有真实主机、账号或密码。

## 4. Git 审查

建议先只提交文档；不要直接执行不经检查的 `git add .`。

```bash
git init
git status --short --ignored
# 明确列出本次希望提交的文档与模板：
git add README.md CHANGELOG.md CONTRIBUTING.md SECURITY.md requirements.txt
git add .gitignore .gitattributes .env.example docs .github
git diff --cached --stat
git diff --cached
# 确认没有秘密或未经批准的内容后再提交：
git commit -m "docs: add warehouse dashboard documentation"
```

添加应用源码应是后续单独审查的提交。忽略规则会挡住原私有脚本名字；不要用 `git add -f` 绕过这一保护。

`.gitignore` 只影响未跟踪文件，不会清除已经提交的内容，也不会清除 Git 历史。

## 5. 如果凭据曾被提交

1. 立即联系凭据所有者，撤销或轮换相关凭据。
2. 按组织流程评估泄露范围，包括 Fork、Clone、缓存、日志及公开历史。
3. 由维护者依 GitHub 官方指南处理敏感历史；不能只删除当前文件后认为已经解决。
4. 完成检查后再重新发布。

不要在公开 Issue 中张贴秘密来说明问题。

## 6. 仓库设置

- [ ] 替换 `SECURITY.md` 中尚未配置的私密报告联系方式。
- [ ] 若适用，由维护者启用 GitHub 私密漏洞报告；未启用前不要声称该渠道可用。
- [ ] 根据仓库类型与可用性检查 secret scanning / push protection 设置。
- [ ] 填写 Description、Topics、维护状态及目标使用者。
- [ ] 未提供 CI、可运行演示或完整测试套件时，不添加虚假的“build passing”徽章。
- [ ] 添加实际验证的 Python / 驱动 / 数据库兼容说明。
- [ ] 获批后添加许可证，再决定公开范围。

推荐 Description：

```text
Local warehouse inventory dashboard with NetVol analytics, stock coverage, aging, replenishment checks, Excel export and background analysis.
```

推荐 Topics：`python`、`oracle`、`warehouse-management`、`inventory-dashboard`、`echarts`、`sqlite`。

## 官方参考（查看时以官方最新文档为准）

```text
https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository
https://python-oracledb.readthedocs.io/en/latest/user_guide/installation.html
```
