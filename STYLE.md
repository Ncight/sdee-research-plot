# STYLE.md — SDEE / Elsevier 期刊投稿图样式规范

> 配套 [SKILL.md](SKILL.md)。本文件覆盖 rcParams、字号、字体、颜色、布局、caption、图例、对数轴、输出、自检清单。
> Panel label `(a)/(b)/...` 的位置已由 [ADR-0001](ADR-0001-panel-label.md) 拍板，本文件遵循该决议。

---

## 1. `rcParams` 模板（一次设置，全图生效）

```python
import matplotlib as mpl

def set_pub_style():
    mpl.rcParams.update({
        # ---- Fonts ----
        "font.family":       "serif",
        "font.serif":        ["Times New Roman", "DejaVu Serif", "serif"],
        "mathtext.fontset":  "stix",                # 配合 serif 的数学字体
        "font.size":         9,
        "axes.titlesize":    10,
        "axes.labelsize":    9,
        "xtick.labelsize":   8,
        "ytick.labelsize":   8,
        "legend.fontsize":   8,
        # ---- Lines ----
        "axes.linewidth":    0.6,                   # spine 0.6 (稳态)
        "lines.linewidth":   1.0,
        "patch.linewidth":   0.5,
        # ---- Ticks ----
        "xtick.direction":   "in",
        "ytick.direction":   "in",
        "xtick.major.size":  3,
        "ytick.major.size":  3,
        "xtick.major.width": 0.6,
        "ytick.major.width": 0.6,
        # ---- Grid (默认关闭) ----
        "axes.grid":         False,
        "grid.linewidth":    0.4,
        "grid.alpha":        0.5,
        # ---- Save ----
        "savefig.dpi":       600,                   # 投稿硬要求
        "savefig.bbox":      "tight",
        "savefig.pad_inches": 0.02,
        "pdf.fonttype":      42,                    # TrueType 嵌入 (必须!)
        "ps.fonttype":       42,
        "figure.autolayout": False,                 # 禁用，避免破坏 3D
    })
```

**所有 SDEE 脚本第一行调 `set_pub_style()`。** 不调 = 字体落到 DejaVu Sans，被审稿人挑刺。

---

## 2. 字号层级

### 2.1 标准（曲线 panel + 图像 panel 通用）

| 元素 | 字号 | 说明 |
|---|---|---|
| panel letter `(a)` (per ADR-0001) | **8 pt bold serif** | panel 外左上 |
| panel title (per ADR-0001) | **8 pt bold serif** | panel 外居中 |
| 轴 label | 8 pt | mathtext 自动 stix |
| 轴 tick | 7 pt | direction='in' |
| 注释 / 图例 | 6-7 pt | 紧凑型 6.5 pt |
| 极小辅助 (layer ID) | 4.5-5.5 pt | 不低于 4.5 |

### 2.2 Elsevier 硬底线

**6 pt** 是绝对最小；密图允许 5.4 pt 折中，确保 600 dpi 仍可读。

---

## 3. 字体 / 数字 / 单位（最常被审稿挑刺）

### 3.1 变量斜体 vs 单位正体（**必背**）

```python
✅  ax.set_xlabel(r"$V_s$ (m/s)")            # 变量斜体, 单位正体
✅  ax.set_ylabel(r"$G\,/\,G_{\max}$")       # \, 给薄空隙
✅  text  = f"$D_g$ = {value:.2f} m"          # 变量斜体, "= 27.25 m" 正体
✅  text  = r"$\gamma$ = 1$\times$10$^{-3}$"  # 希腊字母数学模式
✅  text  = "$V_{s30}$ = 272 m/s"             # 多字符下标必须 {}

❌  ax.set_xlabel("Vs (m/s)")                 # 变量没斜体
❌  ax.set_ylabel(r"$V_s (m/s)$")             # 单位被斜体了
❌  f"{val:.2f}m"                              # 单位前没空格
❌  "$V_s2$"                                  # 多字符下标缺 {}
```

### 3.2 数字格式

| 项 | 规则 | 示例 |
|---|---|---|
| 小数点 | `.` (period)，不用 `,` | `27.25` |
| 千分位 | `,` | `13,609 m²` |
| 时间精度 | `.2f` | `0.50 s` |
| 物理量精度 | `.4f`（视情 `.2f`–`.4f`） | `0.7813`、`27.25` |
| 百分号 | 紧贴数字，无空格 | `17.0%` |
| 范围 | en-dash `–` 不带空格，**不是 hyphen** | `180–360 m/s` |
| 单位前 | **必须有空格** | `27.25 m`、`9.81 m/s²` |
| 平方/立方 | `^{2}` 上标 | `m$^2$` `m$^3$` `m/s$^2$` |
| 科学计数法 | **不用**；改 `1×10⁻³` 或调单位 | |

### 3.3 Panel title 命名规则

按 [ADR-0001](ADR-0001-panel-label.md)，**字母与 title 分离 + 同行放在 panel 外**：

- **字母**：`(a)` 小写 + 圆括号，panel 外左上 axes-frac (0.0, 1.02) ha='left'
- **title**：sentence case（仅首词大写 + 专名）、≤6 词、不加句号，panel 外居中 axes-frac (0.5, 1.02) ha='center'

```python
add_panel_label_and_title(ax, "a", title="3D isometric view")
# 不是 "Building 3D isometric view"（去掉冗余前缀）
# 不是 "(a) 3D isometric view" 合体（字母 + title 分两个 ax.text）
# 不是 "3D Isometric View"（Title Case 错）
# 不是 "3D isometric view."（句号错）
```

### 3.4 希腊字母 / 特殊符号

| 字符 | LaTeX | Unicode |
|---|---|---|
| γ ξ β α θ μ ρ φ | `$\gamma$ \xi \beta \alpha \theta \mu \rho \phi` | γ ξ ... |
| ± | `$\pm$` | ± |
| × | `$\times$` | × |
| ° | `$^\circ$` | ° |
| ≤ ≥ | `$\le$ \ge` | ≤ ≥ |

希腊字母**永远斜体**（mathtext 模式自动）。

---

## 4. 颜色 / 线宽 / zorder

### 4.1 二元高亮策略

> 关键 2–3 个对象用饱和色，其余统一灰 + dotted。**B/W 打印仍可分辨。**

```python
COLOR_TOWER_RED   = "#C92729"     # 工程主红
COLOR_L1_BLUE     = "#1a5490"     # 深蓝（次关键）
COLOR_L16_PURPLE  = "#4B0082"     # 深紫（次关键）
COLOR_OTHER_GREY  = "#9b9b9b"     # 中灰陪衬（B/W friendly）
COLOR_BEDROCK     = "#5C3317"     # 棕（基岩界面）
```

陪衬曲线统一：`linestyle=":", alpha=0.35, lw=0.8, zorder=2`
高亮曲线统一：`alpha=0.85, lw 1.4–2.0, zorder 8–10`

### 4.2 区域填充色（半透明）

```python
"#fff4cc"  alpha=0.65   # 浅黄高亮带
"#cfe3f7"  alpha=0.70   # 浅蓝（软层）
"#d8cfc4"  alpha=0.55   # 浅棕灰（基岩区）
```

`zorder=0` 必须置底。

### 4.3 全局色板（登记到 `figstyle.COLORS`）

```python
COLORS = {
    "struct":         "#C92729",
    "struct_dark":    "#7A0E10",
    "tower_fill":     "#D9E5F2",
    "tower_edge":     "#1F77B4",
    "plate_fill":     "#FFD9D9",
    "plate_edge":     "#C92729",
    "soil":           "#5DA487",
    "tower_centroid": "#0FB1FF",
    "plate_centroid": "#D633A8",
    "bbox":           "#808080",
    "grid":           "#E0E0E0",
    "text":           "#202020",
}
```

→ **新增颜色必须登记**到 `COLORS`，禁用 `'red'/'blue'` 裸字符串。

### 4.4 线宽分级

| 角色 | linewidth |
|---|---|
| Spine / 边框 | **0.6** (全图统一) |
| 网格主刻度 | 0.4 (`#cccccc`) |
| 网格次刻度 | 0.2 (`#e8e8e8`) |
| 层界虚线 | 0.35 (`#b8b8b8` `:`, alpha 0.55) |
| 陪衬曲线 (grey dotted) | 0.8 (alpha 0.35) |
| 次关键高亮 | 1.4 (alpha 0.85) |
| 主对象高亮 | **2.0–2.2** |
| 阶梯主线 | 2.5 |
| 关键参考线 (黑色 ±0.000) | 2.5 (zorder 8) |
| 工程红线 (D_g/D_l/±0.000) | 2.2 (dashed=局部) |
| Bracket 括号 | 0.6 |
| 注释箭头 | 0.7 (颜色 = 字色 = 对象色) |
| Bedrock interface | 1.8 (棕色) |

### 4.5 zorder 分级（**关键约定**）

```
0   背景填充 / 网格
1   辅助虚线（层界）
2   陪衬曲线
4-5 主曲线 / 标记
6   带框文字
7   二级辅助线
8   一级强调线 (±0.000 / bedrock)
9   普通文字
10  主对象 (红线、关键边界)
11  注释 / 箭头
15  参考曲线
```

### 4.6 标记规则

| 项 | 值 |
|---|---|
| 数据点 marker | `markersize=2.4`, `markeredgewidth=0.4`, `markeredgecolor="white"` |
| 特征标记 (centroid 星) | `markersize 7–11`, `markeredgewidth 0.6`, 黑边 |
| 文字框 bbox | `boxstyle="round,pad=0.20–0.30"`, `linewidth=0.4`, `alpha=0.95` (不 1.0) |

---

## 5. 画布 / margins / 布局

### 5.1 双栏图（最常用，190 mm 宽）

```python
FIG_W = 19.0 / 2.54     # 190 mm 双栏
FIG_H = 11.5 / 2.54     # 单行 3 panel
# 2×2 方阵: FIG_H = 18.5–19.0 / 2.54
# 通栏长图: FIG_H = 7–9 cm
```

### 5.2 gridspec margins（手动指定，**不用 `tight_layout`**）

```python
# 单行 N panel
gs = fig.add_gridspec(1, 3,
                      left=0.06, right=0.985,
                      top=0.92, bottom=0.10,     # top=0.92 留 panel 上方 title 行
                      wspace=0.30)

# 2×N 曲线 panel
gs = fig.add_gridspec(2, 3,
                      left=0.075, right=0.985,
                      top=0.95, bottom=0.06,
                      wspace=0.10, hspace=0.22)  # SDEE 统一 2×N hspace=0.22

# 2×2 图像 panel (set_box_aspect=1.0 + 截图)
gs = fig.add_gridspec(2, 2,
                      left=0.05, right=0.985,
                      top=0.95, bottom=0.035,
                      wspace=0.06, hspace=0.10)  # 图像 panel 例外: hspace=0.10
```

| 参数 | 推荐 |
|---|---|
| `left` | 0.05–0.075 |
| `right` | 0.985 |
| `top` | **0.92–0.96**（必须留 panel 上方 title 行） |
| `bottom` | 0.035–0.10 |
| `wspace` 密图 | 0.06–0.12 |
| `wspace` 稀疏 | 0.25–0.32 |
| `hspace` 曲线 2×N | **0.22**（统一） |
| `hspace` 图像 2×N | **0.10**（`set_box_aspect=1.0` 例外） |

### 5.3 Panel label + title 位置（已统一为 ADR-0001 / F1）

```python
from figstyle import add_panel_label_and_title

# 多 panel 组图
add_panel_label_and_title(ax_a, "a", title="3D isometric view")
add_panel_label_and_title(ax_b, "b", title=r"$V_s$ profile")

# 参数化网格的 row 1 col title
add_panel_label_and_title(ax, letter, title=f"{pga} gal")
# 参数化网格的 row 2 仅字母（col title 与 row 1 共享）
add_panel_label_and_title(ax, letter, title=None)

# 单 panel 独立导出: 字母不需要 (文件名已含)
add_panel_label_and_title(ax_a, "a", title="3D isometric view",
                          show_letter=False)
```

→ **绝不用**：①字母内置左上 + bbox（遮 panel 内容）；②`fig.text` 写字母（跨 sharey 难对齐）；③底部合体 `"(a) Title"` caption。详见 [ADR-0001](ADR-0001-panel-label.md)。

---

## 6. 图例 / 文字 / 注释

### 6.1 图例（手工构造 handles，紧凑参数）

```python
from matplotlib.lines import Line2D

handles = [
    Line2D([], [], color=COLOR_TOWER_RED, lw=2.0, label="主对象"),
    Line2D([], [], color=COLOR_OTHER_GREY, lw=0.8, alpha=0.5,
           linestyle=":", label="陪衬"),
]
ax.legend(handles=handles,
          fontsize=6, ncol=1,
          loc="lower left",
          bbox_to_anchor=(0.025, 0.025),     # 必须 ≥0.020 内缩
          framealpha=0.95,                    # 不 1.0
          edgecolor="#808080",
          borderpad=0.32, labelspacing=0.30,
          handlelength=1.1)
```

要点：
- **手工构造 handles**（避免自动收集顺序乱）
- 位置避数据：先看哪些象限空 → 选最空角 → `bbox_to_anchor` 微偏 0.020–0.030
- 紧凑三件套：`borderpad=0.32, labelspacing=0.30, handlelength=1.1`
- **永远不用** `loc="best"`（matplotlib 常糊在数据上）

### 6.2 普通文字

```python
ax.text(x, y, "...",
        fontsize=LABEL_FS, family="serif",
        ha=..., va=...,
        linespacing=1.20,
        color="#1a5490",
        zorder=9)
```

### 6.3 带框注释（bbox）

```python
bbox=dict(boxstyle="round,pad=0.30",         # 0.20 紧凑 / 0.30 普通
          facecolor="white",
          edgecolor="#1a5490",                # 与字色同源
          linewidth=0.4,
          alpha=0.95)
```

### 6.4 箭头注释

```python
ax.annotate("text",
            xy=arrow_tip, xytext=text_anchor,
            arrowprops=dict(arrowstyle="->", color=COLOR, lw=0.7),
            fontsize=LABEL_FS, family="serif",
            ha=..., va=...,
            zorder=11)
```

`lw=0.7` 是箭头线宽硬规则；颜色 = 字色 = 对象色。

### 6.5 禁止遮挡（**最常被审稿挑刺**）

> 图例 / 文字 / bbox / bracket / scale bar / gnomon **绝不允许**遮挡：
> ① spine ② 数据主体 ③ 其它标注。
> 一旦发现，立刻迁位，**不要靠 alpha 蒙混**。

**A. 图例位置选择三步**：① 渲一遍看数据落哪些象限 → ② 选最空角 → ③ `bbox_to_anchor` 微偏 0.020–0.030。若 4 角都满 → 迁出 axes：`bbox_to_anchor=(1.02, 1.0), loc="upper left"` 并 `gridspec.right` 收 0.02。

**B. bbox 不能跨 spine**：text anchor 距 spine ≥ 2% axes-frac；`clip_on=True`（默认）。

**C. Bracket / 旋转 90° 标注**：bracket 整段（含文字）画在 spine 外的边距，**不挤数据区**；`rotation=90` 时 bbox 高度大，必须先 `fig.canvas.draw()` 验 `get_window_extent()`。

**D. 密集区放文字**：白色描边兜底
```python
import matplotlib.patheffects as pe
ax.text(x, y, "label", fontsize=LABEL_FS, family="serif",
        color="black", zorder=12,
        path_effects=[pe.withStroke(linewidth=2, foreground="white")])
```
白晕是兜底不是常规；优先迁位。

**E. Scale bar**：左下或右下角，距图边 20–30 px 内缩；不与图例 / 参数表同矩形带。

**F. Gnomon / 北针**：axes-frac `(0.08, 0.86)` 类左上角，所有部件必须 `0 < axes-frac < 1`，**不靠 `clip_on=False` 让箭头穿出 spine**。

---

## 7. 几何放置 / 防遮挡机制（`layout.py`）

复杂 panel（≥ 3 个标签 + 数据线 + bbox）必用 `layout.py` 注册 + auto-place + assert，否则常需 5+ 轮"循环猜偏移"。

### 7.1 Layer 1 — bbox 注册 + 几何 + 断言

```python
from layout import (LayoutRegistry, bboxes_overlap, overlap_amount,
                    clearance_to, assert_no_overlap)

reg = LayoutRegistry()
reg.add_text("title", ax, x, y, "...", fontsize=7)
reg.add_rect("tower", ax, (215, 215), 70, 70, facecolor="red")
reg.add_marker("P1_marker", ax, 534, 16, s=80)
reg.add_line("d_tower_P1", ax, (250, 250), (534, 16), linestyle="--")

reg.freeze(fig)                              # 抓真实渲染 bbox
assert_no_overlap(reg, [("P2_label", "tower"), ...])    # 失败 SystemExit
reg.to_json("layout.json")                              # sidecar 持久化
```

| 函数 | 作用 |
|---|---|
| `LayoutRegistry.add_text/rect/marker/line` | 注册元素 |
| `freeze(fig)` | 强制 `canvas.draw()` 后抓 `get_window_extent()` |
| `bboxes_overlap` / `overlap_amount` | 纯几何判定 |
| `clearance_to(reg, name_move, name_avoid, axis, safety)` | 算要移多少 |
| `assert_no_overlap(reg, pairs, tol)` | 渲前断言；失败阻止出图 |

**陷阱**：marker 的 `get_window_extent()` 在 PathCollection 上**高估** bbox（返回路径顶点框）。`layout.py` 内部已用 `s` (points²) → `sqrt(s)` 直径 + dpi 换算修正。

### 7.2 Layer 2 — 线距离 + 优先级自动放置

```python
from layout import auto_place_text, assert_clear_of_lines

auto_place_text(
    reg, "P2_label", ax, anchor=(18, 482), text="P2",
    preference_keys=["NE_med", "E_med", "SE_med", "S_below_far"],
    avoid_bbox_names=["tower", "title", "P2_marker"],
    avoid_line_names=["d_tower_P1", "d_tower_P2"],
    bbox_tol=2.0, line_min_dist=8.0,
    fontsize=7, family="serif", fig=fig)
# 按优先级试候选；返回首个 clear 全部约束的位置

assert_clear_of_lines(reg, {"P2_label": ["d_tower_P2"]}, min_dist=8.0)
```

预定义偏移（21 个）：`NE_close/med/far`、`E_same/med/far`、`SE/S/SW/W/NW/N` 全方位 × close/med/far。

### 7.3 工作流模板

```
1. reg.add_marker / add_rect / add_line    ← 注册结构 + 边界 + 主对象
2. reg.freeze(fig)                          ← 基础 bbox
3. for label in 标签清单:
       auto_place_text(reg, ..., avoid_*=...)
4. reg.freeze(fig)                          ← 最终 bbox
5. assert_no_overlap + assert_clear_of_lines  ← 不通过抛错不出图
6. reg.to_json + fig.savefig                 ← 持久化 + 落盘
```

---

## 8. 对数轴 / 自定义刻度

```python
from matplotlib.ticker import LogLocator

# log x
ax.set_xlim(1e-6, 1e-2)
ax.xaxis.set_minor_locator(LogLocator(base=10,
                                      subs=np.arange(2, 10) * 0.1,
                                      numticks=12))
ax.grid(True, which="major", color="#cccccc", linewidth=0.4)
ax.grid(True, which="minor", color="#e8e8e8", linewidth=0.2)

# 自定义深度 Y 轴（反转 + 模型底另显）
major_ticks = [0, 10, 20, 30, 40, 50, 60, 70]
ax.set_yticks(major_ticks)
ax.set_yticks([total_depth_m], minor=True)
ax.set_yticklabels([f"{total_depth_m:.2f}"], minor=True,
                   fontsize=LABEL_FS - 0.6, color="#606060")
ax.set_ylim(total_depth_m + 1.5, -4.0)         # 反转 + 缓冲
```

X 轴下限**抬高一档**避免数据贴轴：`x_min = 130.0  # 数据最小 ~150`

---

## 9. 输出 (`save_fig` 模板)

```python
from pathlib import Path

OUT_DIR = Path(r"...")
OUT_DIR.mkdir(parents=True, exist_ok=True)

def save_fig(fig, name: str, formats=("png", "pdf")):
    for ext in formats:
        p = OUT_DIR / f"{name}.{ext}"
        fig.savefig(p, format=ext)
```

**同时输出 PDF + PNG + TIFF**：PDF 矢量投稿，PNG 自检 / 预览，TIFF 部分期刊要求：

```python
fig.savefig(p / "fig.tif", format="tiff",
            pil_kwargs={"compression": "tiff_lzw"})
```

---

## 10. 渲染后遮挡扫描（**绘图完毕后必跑**）

> §6.5 是绘图前预防；本节是绘图后后置检查。**两者缺一不可**。

### 10.1 扫描脚本（`figstyle.scan_overlap`）

```python
import numpy as np
from matplotlib.transforms import Bbox

def scan_overlap(fig, sample_step: int = 5, verbose: bool = True):
    """绘图完毕扫描 3 类遮挡。Returns list[dict] of violations."""
    fig.canvas.draw()
    violations = []

    for ax in fig.axes:
        ax_bb = ax.get_window_extent()
        decos = []
        leg = ax.get_legend()
        if leg is not None:
            decos.append(("legend", leg.get_window_extent()))
        for t in ax.texts:
            try:
                decos.append((f"text<{(t.get_text() or '')[:30]}>",
                              t.get_window_extent()))
            except RuntimeError:
                continue
        for p in ax.patches:
            try:
                bb = p.get_window_extent()
                if bb.width > 1 and bb.height > 1:
                    decos.append((f"patch<{p.get_label() or type(p).__name__}>",
                                  bb))
            except (RuntimeError, AttributeError):
                continue

        # ① 越出 spine
        for name, bb in decos:
            if (bb.x0 < ax_bb.x0 - 0.5 or bb.x1 > ax_bb.x1 + 0.5 or
                bb.y0 < ax_bb.y0 - 0.5 or bb.y1 > ax_bb.y1 + 0.5):
                violations.append(dict(kind="spine_out", ax=ax, name=name))

        # ② decoration 覆盖曲线
        for line in ax.get_lines():
            xs = np.asarray(line.get_xdata())
            ys = np.asarray(line.get_ydata())
            if len(xs) == 0:
                continue
            step = max(1, len(xs) // 50)
            for x, y in zip(xs[::step], ys[::step]):
                if not (np.isfinite(x) and np.isfinite(y)):
                    continue
                px, py = ax.transData.transform((x, y))
                for name, bb in decos:
                    if bb.contains(px, py):
                        violations.append(dict(kind="data_covered", ax=ax,
                                               name=name,
                                               line=line.get_label(),
                                               at=(float(x), float(y))))
                        break

        # ③ decoration 互相重叠
        for i in range(len(decos)):
            for j in range(i + 1, len(decos)):
                n1, b1 = decos[i]; n2, b2 = decos[j]
                if Bbox.intersection(b1, b2) is not None:
                    violations.append(dict(kind="deco_overlap", ax=ax,
                                           a=n1, b=n2))

    if verbose:
        if violations:
            print(f"[scan_overlap] {len(violations)} violations")
        else:
            print("[scan_overlap] OK — no occlusion")
    return violations
```

### 10.2 修复策略表

| 违规 | 第 1 招（迁位） | 第 2 招（缩尺寸） | 第 3 招（最后手段） |
|---|---|---|---|
| `spine_out` 图例伸出 | `bbox_to_anchor` 内缩 0.02–0.05 | `ncol=2` 横向压扁 | 迁出 axes: `bbox_to_anchor=(1.02, 1.0)` |
| `spine_out` bbox 跨边框 | text anchor 改 ha/va | 缩字号 0.5 pt | `clip_on=True`（默认） |
| `data_covered` 图例盖曲线 | 换象限 | `ncol` 翻倍 | path_effects 白晕兜底 |
| `data_covered` bbox 盖 polygon | 文字 anchor 移空白象限 | 缩字号 | leader-line callout 甩到外边 |
| `deco_overlap` scale bar 压表 | scale bar 入图（`y_off + h - INSET`） | scale bar 缩短 | 删 scale bar 改坐标轴标尺 |

**禁止动作**：`framealpha→0` 或 `alpha→0.5` 蒙混。这些不解决 `data_covered`，只把问题藏起来。

### 10.3 闭环工作流

```python
from figstyle import set_pub_style, save_fig, scan_overlap

set_pub_style()
fig = build_figure(...)

for attempt in range(3):
    violations = scan_overlap(fig)
    if not violations:
        break
    apply_overlap_fixes(fig, violations)
else:
    raise RuntimeError(f"Cannot resolve {len(violations)} occlusions")

save_fig(fig, "figX")
```

### 10.4 视觉兜底

`scan_overlap` 用 bbox 矩形会**漏报**：
- decoration 在曲线之间穿过 → bbox 误报
- polygon 边界精细遮挡 → bbox 不报但视觉有

→ **裁切回看必做**（即使 `scan_overlap` 通过）：

```python
from PIL import Image
img = Image.open('out/figX.png'); W, H = img.size
for name, box in [("upper_left",  (0,    0,    W//2, H//2)),
                  ("upper_right", (W//2, 0,    W,    H//2)),
                  ("lower_left",  (0,    H//2, W//2, H)),
                  ("lower_right", (W//2, H//2, W,    H))]:
    img.crop(box).save(f'_inspect_{name}.png')
# 用 Read 工具读回 4 块逐一目检
```

---

## 11. 投稿前自检清单

```
[ ] set_pub_style() 在第一行调用
[ ] 字号统一 (panel letter & title 都 8 pt bold serif per ADR-0001)
[ ] 所有 spine / tick width = 0.6
[ ] zorder 与重要性匹配（陪衬 ≤ 2，主曲线 ≥ 4，注释 ≥ 9）
[ ] 灰陪衬 + 关键色高亮，B/W 打印仍可分辨
[ ] 数学符号全用 LaTeX，多字符下标必有 {}
[ ] 单位前有空格 (27.25 m)；千分位 , (13,609 m²)；范围 en-dash (–)
[ ] 无科学计数法 (不要 1e-3, 用 1×10⁻³ 或换单位)
[ ] PDF fonttype = 42，DPI = 600，bbox="tight"
[ ] Panel letter 在 panel 外左上 (per ADR-0001 / F1), 无 bbox 遮罩
[ ] Panel title 在 panel 外居中, sentence case, ≤ 6 词, 无句号
[ ] 图例落空白象限不遮数据；手工构造 handles；禁用 loc="best"
[ ] bbox_to_anchor ≥ 0.020 内缩, bbox 不出 spine
[ ] Scale bar 在图像内左下/右下，与图例分处不同矩形带
[ ] 颜色全部从 figstyle.COLORS 取，无 'red' 裸字符串
[ ] **scan_overlap(fig) 返回空 violations**
[ ] **裁切回看 4 块每块目检通过**
[ ] 含 ≥ 3 个标签：用 layout.py 注册 + auto_place_text，不允许手工偏移猜
[ ] assert_no_overlap + assert_clear_of_lines 在 fig.savefig 之前
[ ] 同时输出 PNG + PDF (+ TIFF 若期刊要求)
```

---

## 12. 一句话总结

> 投稿图样式 = **Times+STIX / fonttype 42 / 600 dpi** × **panel letter+title 外置 (ADR-0001)** × **统一 figstyle.COLORS + zorder 分级** × **`scan_overlap` 自动 + 裁切回看双重检查**。
