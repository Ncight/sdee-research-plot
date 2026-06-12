# ADR-0001: Panel label `(a)/(b)/(c)/(d)` 位置规范

- **状态**：Accepted
- **日期**：2026-05-11
- **范围**：所有 SDEE / Engineering Structures / EESD 投稿组图
- **取代**：先前混用的三种风格（底部合体 caption、figure-coord 外置字母、内置 axes-frac + bbox）

## Context

SDEE 投稿组图历史上出现过三种字母放置风格并存：

1. **底部合体 caption**：`"(a) 3D isometric view"` 单行 5.4–7 pt bold 放在 panel 下方
2. **figure-coord 外置字母**：`fig.text(0.005, 0.96, "(a)", 9pt bold)` + title 通过 `ax.text(0.5, 1.02, ...)` 单独放
3. **panel 内 axes-frac (0.025, 0.975) + 白色半透明 bbox**：字母 9 pt bold + bbox alpha 0.85 防遮罩

当尝试把所有图统一到风格 3（内置 + bbox，初次决议）时发现**真实问题**：

**白色 bbox 在图像 panel（建筑 3D 截图、FEM 网格截图、平面图）上会遮挡 panel 内容** — X/Y/Z 轴指示器、视角标签、建筑左上轮廓、panel 内已有的 `"FFM extraction points (surface)"` 类左上 bbox 都被压。

风格 1 没有这个问题但与现代期刊视觉惯例偏离；风格 2 跨 sharey 难对齐且 figure-coord 维护成本高。

## Decision

**字母移到 panel 上方外侧，与 title 同处一行（F1 布局）**：

```python
def add_panel_label_and_title(ax, letter, title=None, show_letter=True):
    if show_letter:
        ax.text(0.0, 1.02, f"({letter})",
                transform=ax.transAxes,
                fontsize=8, fontweight="bold", family="serif",
                ha="left", va="bottom")
    if title:
        ax.text(0.5, 1.02, title,
                transform=ax.transAxes,
                fontsize=8, fontweight="bold", family="serif",
                color="#000000",
                ha="center", va="bottom")
```

具体规格：

| 参数 | 字母 | title |
|---|---|---|
| 坐标系 | axes-frac | axes-frac |
| 位置 | (0.0, 1.02) | (0.5, 1.02) |
| 对齐 | ha='left', va='bottom' | ha='center', va='bottom' |
| 字号 | 8 pt | 8 pt |
| 粗细 | bold | bold |
| 字体 | serif | serif |
| 颜色 | 默认黑色 | `#000000` |
| bbox | **无** | 无 |

落地在 `figstyle.add_panel_label_and_title()`，所有图调用同一 helper。

## Alternatives considered

| 方案 | 优缺点 | 为什么没选 |
|---|---|---|
| 风格 1（底部合体 `"(a) Title"` caption） | 当前 fig1/2/3 早期版本；紧凑 | 与现代 SDEE 视觉偏离；参数化网格（Fig 7 PGA 列 title）放不下 |
| 风格 2（figure-coord `fig.text` 字母） | 字母绝对位置可控 | 跨 sharey / 跨 panel 难对齐；维护成本高 |
| 风格 3（panel 内 `(0.025, 0.975)` + 白 bbox alpha 0.85） | 字母贴 panel 内容；bbox 防遮 | **bbox 在图像 panel 上遮 panel 内容**（已证实） |
| F2（字母 + title 合体左对齐 `"(a) 3D isometric view"`） | 更紧凑；左侧像目录条目 | 中央留大块空白；不对称；偏离现代 SDEE 主流 |
| G（panel 内裸字母，去 bbox） | 简单 | 字母在彩色图像上不可读 |
| H（panel 内 + bbox alpha 0.3） | 半透明 | 字母可读性差；仍部分遮 |
| I（字母带白色描边 path effect） | 不需 bbox，任意背景安全 | 600 dpi 印刷下描边边缘有摩尔纹；serif 字体描边效果弱 |
| **本决议 F1**（字母外置左对齐 + title 居中同行） | 完全不遮 panel 内容；图像/曲线 panel 完全一致；与 SDEE 现代论文最常见做法对齐 | 字母与 panel 内容稍远（小代价）|

## Trade-offs / Consequences

**得到的**：

- **永远不再有字母 bbox 遮挡 panel 内容问题** — 图像、网格、复杂背景任意 panel 安全
- **图像 panel / 曲线 panel 用同一规格**，不需"图像 panel 类例外"分类
- **字母 + title 视觉同行**，权重平衡（同字号同 baseline，左 / 中分布）
- **helper 函数 5 行实现**，未来新图直接调用

**失去的**：

- 字母与对应 panel 内容的视觉贴近性变弱（小代价；SDEE caption 文字会重新建立 panel→内容关联）
- 部分老期刊（pre-2015）的"字母粗体大字号 anchor"传统不复存在；本决议字号 8 pt 等同 title

**横向影响**：

- `gridspec.top` 必须为 panel 上方 title 行留 ~3% figure 高度 — 推荐 `top=0.92~0.96`
- 单 panel 独立导出（如 Fig 3 拆分）通过 `show_letter=False` 绕开（字母对单图无意义）
- 参数化网格（Fig 7/8/9 类 row=量 × col=参数）：col title 仅 row 1 写，row 2 仅字母（`title=None`）

## How to apply

```python
from figstyle import add_panel_label_and_title

# 多 panel 组图
add_panel_label_and_title(ax_a, "a", title="3D isometric view")
add_panel_label_and_title(ax_b, "b", title="Top plan view")

# 参数化网格 row 1: col title 写
add_panel_label_and_title(ax_v_70, "a", title="70 gal")
# 参数化网格 row 2: 共享 col title, 仅写字母
add_panel_label_and_title(ax_m_70, "d", title=None)

# 单 panel 独立导出
add_panel_label_and_title(ax_a, "a", title="3D isometric view",
                          show_letter=False)
```

**反模式（不要做）**：

```python
# 不要：fig.text 写字母（跨 sharey 难对齐）
fig.text(0.005, 0.96, "(a)", fontsize=11, fontweight="bold")

# 不要：panel 内 + bbox（图像 panel 上会遮）
ax.text(0.025, 0.975, "(a)", transform=ax.transAxes,
        bbox=dict(facecolor="white", alpha=0.85))

# 不要：底部合体 caption
ax.text(0.5, -0.025, "(a) 3D isometric view",
        transform=ax.transAxes, ha="center", va="top")
```

## Verification

8 张图渲染后目检：
- 字母在 panel 上方外侧左对齐，与 title 同行
- panel 数据区无任何遮挡（包括图像 panel 的复杂背景）
- 参数化网格的 row 2 仅字母无 title

Render time ~5s per fig；裁切 4 块回看 + `scan_overlap()` 自动检查。

## References

- 决议过程：2026-05-11 与用户的 grill-with-docs 会话（5 题决议链）
- 修复的真实问题：Fig 1 panel (a) `(a)` bbox 遮 X/Y/Z 轴指示器；Fig 6 panel (a) 字母被 panel 内 `"FFM extraction points"` bbox 完全盖（zorder 冲突）
