# 安装说明

## 一行安装

```bash
npx skills add xigua0626/fashion-mannequin-three-view
```

## 手动安装

把本仓库完整复制到当前运行时的 skills 目录，目录名保持为 `fashion-mannequin-three-view`。

| Runtime | 推荐路径 |
|---|---|
| Codex | `~/.codex/skills/fashion-mannequin-three-view/` |
| Claude Code | `~/.claude/skills/fashion-mannequin-three-view/` |
| Cursor | `~/.cursor/skills/fashion-mannequin-three-view/` |
| OpenCode / OpenClaw / Hermes / Gemini CLI | 使用对应工具的 skills 目录，保留 `SKILL.md` 在目录根部 |

Codex 手动安装示例：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/xigua0626/fashion-mannequin-three-view.git ~/.codex/skills/fashion-mannequin-three-view
```

## 更新

```bash
cd ~/.codex/skills/fashion-mannequin-three-view
git pull
```

如果使用其他运行时，把路径替换为对应 skills 目录。

## 验证

```bash
test -f ~/.codex/skills/fashion-mannequin-three-view/SKILL.md && echo "installed"
test -f ~/.codex/skills/fashion-mannequin-three-view/references/gpt-image-2-template.md && echo "template ok"
```

安装后可测试：

```text
用 fashion-mannequin-three-view，基于这两张正背面服装图，输出 GPT Image 2 三视图 prompt，不要直接生成。
```
