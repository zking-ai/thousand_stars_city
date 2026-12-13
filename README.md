# 万界共识体与永耀大陆｜Git + Obsidian

本仓库于 2026-12-13 建立。真正的本地 Git 历史，不是模拟提交。默认检出 main。

- [[世界观设定总档案]]：已批准世界观的重建摘要，基于此前 v0.2.0 档案及对话，并非 Space 的逐字导出。
- [[分支管理与合并规则]]：分支、版本及批准流程。
- [[原始资料索引]]：三份原始文档的名称与出处；本轮无法导出原始文件，未伪造副本。
- [[冲突检查清单]]、[[主线版本记录]]、[[扩写路线图]]。

## Windows 使用
解压整个文件夹（包含隐藏的 `.git`），在 Obsidian 中选择「打开文件夹作为仓库」。在该目录打开 Git Bash 或 PowerShell：

```bash
git branch
git switch story/blood-demon
git log --oneline --graph --all --decorate
```

血魔分支中的 `故事线/血魔尊者/00-分支说明.md` 是入口。返回正式设定使用 `git switch main`。切换之前先提交或保存修改。后续可在 Obsidian 安装 Git 社区插件，但不是必须；先不要开启自动推送。

建议设置自己的提交身份：`git config user.name "zk"` 及 `git config user.email "你的邮箱"`。仓库未连接任何远端，没有上传到互联网。
