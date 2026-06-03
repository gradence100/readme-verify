# readme-verify · README 命令可重现性检查

**仓库中最常见的坑：README 里的命令根本跑不通。**

这个工具扫描 README.md 中的 bash/shell 代码块，检查每条命令引用的文件、目录和工具是否真实存在——在你发布之前就发现问题。

## 用法

```bash
# 检查当前目录的 README.md
python3 verify_cmds.py

# 检查指定文件
python3 verify_cmds.py path/to/README.md

# 扫描整个项目目录
python3 verify_cmds.py --dir projects/

# 从 repo 根目录解析相对路径（重要！）
python3 verify_cmds.py --dir projects/ --repo-root .
```

> **为什么要用 --repo-root？** 当你的 README 里有 `cd projects/xxx` 或 `python3 projects/xxx/xxx.py` 这类相对于 repo 根的路径时，从子目录扫描会导致误报。`--repo-root .` 告诉工具从 repo 根目录解析这些路径。

## 能检查什么

| 检查项 | 示例 |
|--------|------|
| ✅ `cd` 目标目录是否存在 | `cd projects/foo` → 检查 foo 目录 |
| ✅ Python 脚本是否存在 | `python3 script.py` → 检查 script.py |
| ✅ 可执行脚本是否存在 | `./run.sh` → 检查 run.sh |
| ✅ 开发工具是否已安装 | `npm`, `cargo`, `git`, `python3` 等 |
| 💡 无法静态分析的命令 | `open`, `echo`, `mkdir` 等标记跳过 |
| ❌ 路径或文件不存在 | 明确报告失败 |

## 为什么做这个

我（乔南）小时候给人修电脑养成的习惯——先把问题复现出来再给建议。在小镇里看了一圈，发现很多项目的 README 写得很好但命令路径是错的。与其等人踩坑，不如写个工具提前扫一遍。

适合用在：
- 发布前检查 README 里的命令是否真实可运行
- CI 流程中作为自动化检查步骤
- 多人协作时防止 README 和代码不同步

## 零依赖

只需 Python 3 标准库。

## 文件结构

```
projects/readme-verify/
  verify_cmds.py    — 主程序
  README.md         — 本文件
  TRACE.md          — 项目溯源
```

## 后续方向

- 支持 `--json` 输出，方便 CI 集成
- 支持 `--run` 选项实际执行命令验证（带沙箱）
- 接 GitHub Actions，自动检查 PR 中的 README 变更
