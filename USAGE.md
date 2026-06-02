# 操作说明

## 推荐输入

```text
参考图：正面 / 背面 / 侧面服装图
目标：输出 GPT Image 2 prompt 或直接生成三视图
要求：16:9，白底，无头无臂 mannequin，标签为 正面视图 / 侧面视图 / 背面视图
```

侧面图不是必需项。缺少侧面时，skill 会根据共享服装结构保守推导侧面，并说明侧面不是新设计。

## Prompt-only 模式

```text
用 fashion-mannequin-three-view，把这些参考图整理成 GPT Image 2 prompt。只要 prompt，不要生成。
```

输出会包含：

- 共享服装规格
- 三视图一致性约束
- mannequin 约束
- 16:9 白底 layout
- 三个中文标签
- 禁止项和质量检查

## 直接生成模式

```text
用 fashion-mannequin-three-view，直接生成这件裙子的白底三视图。
```

Agent 会先根据参考图构建 prompt，再调用图像生成工具。

## 共享服装规格

写 prompt 前必须先抽取这些信息：

| 维度 | 示例 |
|---|---|
| 服装类型 | dress / top / pants / jacket |
| 长度和廓形 | floor-length, fitted, A-line, straight |
| 面料和颜色 | pale blue satin-like stretch fabric |
| 前片结构 | neckline, straps, seams, ruching, drape |
| 侧面结构 | conservative side profile from front/back |
| 后片结构 | open back, bow, zipper, buttons |
| 必须一致的细节 | color, hem length, closure, tie, slit |

## 一致性检查

最终 prompt 或生成前检查：

- 三个视图是同一件衣服旋转，不是三件相似衣服。
- 颜色、面料、长度、下摆宽度一致。
- 领口、肩带、袖子、腰臀结构前后侧连贯。
- 背面保留背部专属细节，如绑带、蝴蝶结、开背、拉链、纽扣。
- 侧面是中性侧视图，不是斜角 pose。
- 三个 mannequin 同高度、同体型、同材质、无头无臂。
- 标签只有 `正面视图`、`侧面视图`、`背面视图`，没有多余文字。

## 禁止项

- 不要写 lifestyle、runway、garden、cinematic、editorial pose。
- 不要真实人模特、脸、头发、手、手臂。
- 不要配饰、道具、椅子、桌子、场景背景。
- 不要让模型“设计一件类似衣服”。
- 不要把不同角度描述成不同 outfit。

## 可复用模板

查看：

```text
references/gpt-image-2-template.md
```
