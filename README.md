# Fashion Mannequin Three View Skill

把上传的服装产品参考图，转成一致的 16:9 白底三视图商品图 prompt，或在用户要求时直接生成图片。

核心目标：同一件衣服、同一种无头无臂 mannequin、正面 / 侧面 / 背面三视图一致呈现。

## 适用场景

- 服装三视图：正面、侧面、背面。
- 电商服装商品图 / product spec sheet。
- 把前后侧参考图统一成同一件衣服的三视图。
- 修复三视图里颜色、版型、长度、背部细节不一致的问题。
- 为 GPT Image 2 生成高一致性服装三视图 prompt。

## 快速安装

```bash
npx skills add xigua0626/fashion-mannequin-three-view
```

安装后，在支持 `SKILL.md` 的 Agent 工具里输入：

```text
用 fashion-mannequin-three-view，把这组服装参考图整理成 GPT Image 2 三视图 prompt
```

如果要直接生成：

```text
用 fashion-mannequin-three-view，直接生成 16:9 白底无头无臂 mannequin 服装三视图
```

## 输出规格

| 项目 | 要求 |
|---|---|
| 画布 | 16:9 横向 |
| 背景 | 纯白 `#FFFFFF` |
| 视图顺序 | 正面、侧面、背面 |
| Mannequin | 同一类型，无头、无臂、无手、无脸、无头发 |
| 姿态 | 同比例、同高度、同尺度、直立中性姿态 |
| 标签 | `正面视图`、`侧面视图`、`背面视图` |
| 风格 | ecommerce product sheet / apparel technical presentation |

## 工作流

1. 先检查所有上传参考图，抽取一份“共享服装规格”。
2. 把共享规格作为三视图唯一事实源，不能把每个角度写成不同衣服。
3. 如果缺少侧面参考，基于正面和背面结构保守推导侧面。
4. 锁定三个完全一致的 mannequin。
5. 输出白底 16:9 三栏商品规格图 prompt。
6. 用户只要 prompt 时返回 prompt；用户要求生成时再调用图像生成。

完整操作说明见 [USAGE.md](USAGE.md)。

## 模板

可复用模板位于：

```text
references/gpt-image-2-template.md
```

它包含通用 GPT Image 2 prompt 模板，以及一个 pale icy-blue halter dress 的完整示例。

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── INSTALL.md
├── USAGE.md
├── references/
│   └── gpt-image-2-template.md
└── agents/
    └── openai.yaml
```

## License

MIT
