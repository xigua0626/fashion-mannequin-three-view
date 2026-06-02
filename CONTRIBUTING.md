# 贡献说明

## 修改原则

- `SKILL.md` 是核心入口。
- `references/gpt-image-2-template.md` 必须和 `SKILL.md` 的一致性规则保持同步。
- 不引入真实人模特、生活方式场景或 editorial 语言作为默认输出。
- 不把某个运行时路径写成唯一安装方式。
- 保持中文标签精确为 `正面视图`、`侧面视图`、`背面视图`。

## 本地检查

```bash
test -f SKILL.md
test -f references/gpt-image-2-template.md
test -f agents/openai.yaml
```

扫描单运行时绑定措辞：

```bash
grep -nE "(在 Claude Code|Claude Code skill|Cursor only|Codex 中|^\\[!\\[Claude Code|~/\\.claude/skills/[a-z]|/plugin install\\b)" SKILL.md README.md INSTALL.md 2>/dev/null || true
```

命中示例路径可以保留；命中“唯一安装方式”必须改成多运行时说明。

## 发布

```bash
git tag v1.0.0
git push origin main --tags
```

Release notes 应说明：

- prompt 结构变化
- mannequin / layout 约束变化
- GPT Image 2 模板变化
- 安装或兼容性变化
