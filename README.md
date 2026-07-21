# laoG Codex Pet

“laoG”是一只根据用户参考图制作的 Codex 自定义宠物，保留短黑发、圆框眼镜、白色短袖衬衫、深藏青长裤和左腕黑色方形手表等身份特征。

> 特立潮头，观波澜澎湃，挫锐解纷。庄敬日强，迎霁月光风，不萦于怀。

## 目录

- `package/pet.json`：Codex 宠物清单。
- `package/spritesheet.webp`：透明动画图集，可直接安装。
- `source/reference-01.jpg`：用户提供的角色参考图。
- `source/canonical-base.png`：动作生成时使用的统一角色基准图。
- `source/pet-spec.json`：去除本机路径后的制作规格。
- `qa/contact-sheet.png`：9 个状态的总览图。
- `qa/previews/*.gif`：逐状态动画预览。
- `qa/review.json`、`qa/validation.json`：切帧和图集校验结果。

## 安装

将 `package` 目录中的两个文件一起复制到：

```text
~/.codex/pets/laoG/
  pet.json
  spritesheet.webp
```

## 图集规格

- 图集尺寸：1536 × 1872
- 单元格：192 × 208
- 布局：8 列 × 9 行
- 格式：RGBA WebP
- 状态：idle、running-right、running-left、waving、jumping、failed、waiting、running、review

最终结构校验和视觉 QA 均已通过。
