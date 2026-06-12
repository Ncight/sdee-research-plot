# WORKFLOW.md — SDEE 投稿组图工作流

> 配套 [SKILL.md](SKILL.md)。本文件覆盖 GFE/PrePo 截图 + INP/gjdy 数据驱动的组图工作流：affine 像素映射、跨面板对齐、单位陷阱、自省机制、self-pitfalls、可优化点。
> 样式规范看 [STYLE.md](STYLE.md)；panel label 决策看 [ADR-0001](ADR-0001-panel-label.md)。

---

## 1. 数据来源分层

| 层 | 来源 | 用途 |
|---|---|---|
| **几何（精确）** | INP 节点坐标 + gjdy `Part: Floor(N)-...` 元素分组 | 计算 H、D_g、D_l、形心、面积 |
| **显示（视觉）** | PrePo / GFE 渲染的 PNG 截图 | panel 主图像 |
| **标注数值（精确）** | **从 INP/gjdy 推导**（H = Z_top − Z_grade 等） | 永远不要从截图量取 |
| **空间对齐** | affine 把 INP 世界坐标（m，Y 向上）映射到截图像素（Y 向下） | 标注精确放在视觉位置上 |

---

## 2. 工具链

| 工具 | 用法 |
|---|---|
| `shapely.concave_hull(ratio=0.05~0.10)` | 不规则地下室外缘 |
| `shapely.box()` | 塔楼/裙房（轴对齐矩形） |
| `shapely.affinity.translate(xoff, yoff)` | 平移到 panel 中心（**必须连同 markers / scale_bar 一起**） |
| `skimage.measure.find_contours` | 灰度阈值轮廓（用于 ±0.000 行检测） |
| `matplotlib.transforms.blended_transform_factory(ax.transAxes, ax.transData)` | 把 ±0.000 文字钉在 axes-frac x，y 跟随数据 |

---

## 3. 跨面板对齐策略

- 所有面板统一 `force_xlim = force_ylim = N` + `set_aspect("equal") + set_box_aspect(1.0)` 保证视觉等大
- 立面图共用 `grade_row`，通过同一 `gizmo_frac` 裁剪 → ±0.000 在 axes-frac y 上落同一高度
- 不规则图像（3D、平面）通过自定义 `x_off`、`y_off` 在 frame 内居中
- **平移图像后所有派生位置（polygon / markers / dimension line / scale bar）必须同步平移**；漏掉一个就错位

---

## 4. 处理流程（Workflow）

| 步骤 | 动作 | 失败时退路 |
|---|---|---|
| 1. 解析源数据 | gjdy → `{floor_n: set(elem_id)}`；INP → `{node_id: (x,y,z)}` 和 `{elem_id: [node_ids]}` | INP 大文件（94MB+）→ 只解析需要的元素 |
| 2. 理解源数据 | 跑 `gjdy_inp_corr.py` 输出 `{(floor, type): Z 范围 + XY bbox + 元素数}`，按 Z 中点分区 | 不靠 Part 名字猜，用 Z 中点判定 |
| 3. 理解需求 | 通读用户最新消息 + 参考图，**列出所有约束** | 不确定时**问一句**优于猜错一轮 |
| 4. 设计布局 | 先画 ASCII 草图：frame、image、bracket、label 偏移、星半径 | 用数据-px vs 显示-px vs 点 (point) 三种单位时**写注释明确单位** |
| 5. 实现 | 一次只动 1 个文件 / 1 个 panel；每次改完跑脚本 | Edit 失败 → 先 `Read` 确认当前内容 |
| 6. 自检 | 裁切+读回 + 数值距离检查 + `scan_overlap` | 检查通过才报 done |
| 7. 输出 | 同时保存 PNG + PDF + TIFF，命名清晰 | 投稿要矢量 PDF 时不要 PIL 转栅格 PDF |

---

## 5. 关键逻辑陷阱（**最易踩坑**）

### 5.1 matplotlib 坐标/单位陷阱

| 陷阱 | 症状 | 解法 |
|---|---|---|
| `aspect="equal"` + `set_box_aspect(1.0)` + `force_xlim/ylim` 三方冲突 | `Ignoring fixed x/y limits` 警告 | 三者只能同时满足 1:1 数据 + 1:1 box + 1:1 limits（force_xlim == force_ylim 即可） |
| `FancyArrowPatch.shrinkA/B` 单位是 **point** 不是 data-px | 小尺度下箭头塌缩成 `>< ` 或不可见 | 当 `shrinkA + shrinkB + 头部 > 间距` → 改用显式起止点（不依赖 shrink） |
| `markersize` 单位是 **point** 不是 data-px | 设 `markersize=12` 实际 ~50 显示像素 | 覆盖计算统一换算到 point 或 data-px |
| 图像 y 轴反向（`extent=(0, w, h, 0)`） | "向上" = 减 y，`va="bottom"` baseline 是文本下沿 | 注释明确："image-y 增加方向 = 屏幕向下" |
| `autoscale` 被文字 bbox 撑大 | 旋转 90° 文字垂直占空大 | 显式 `set_xlim/ylim`；必要时 `clip_on=False` 但要算清是否越界 |
| `concave_hull` 的 `ratio` 太小 → 刺状，太大 → 退化为凸包 | 楼层 0 用 0.10，地下室 0.05，塔楼用 `box()` | 不规则程度差异大时分开处理 |

### 5.2 几何坐标陷阱

- **平移图像后所有派生位置必须同步平移**（polygons / markers / dimension line / scale bar）；漏掉一个就错位
- INP 世界坐标 Y 向上，截图像素 Y 向下，**affine 必须翻转 Y**
- 自动裁切白边 (`auto_crop_white`) 会改变图像尺寸；所有 `x_hi/y_bot` 都要从裁切后的图重算

### 5.3 阈值/检测陷阱

- ±0.000 行检测的"宽度阈值"调过 70%、95%、几何反推、80%、75% 5 轮，根因是**没先看 width_profile 直方图**就开始调参
- 下次先打印 profile（histogram），找天然平台间隔点，再选阈值
- 调参类问题：**先画分布，再调阈值**

---

## 6. 自省机制（Self-reflection / verification）

### 6.1 裁切回看（必做）

渲染后**必须**把面板（或局部）裁切+放大读回来：

```python
from PIL import Image
img = Image.open('out/figX.png')
W, H = img.size
b = img.crop((W//2, 0, W, H//2))                       # 取右上 (b) 面板
center = b.crop((bw*0.30, bh*0.30, bw*0.75, bh*0.65))   # 局部放大
center.save('_inspect_b_centroid.png')
```

然后用 `Read` 读回来目检。否则你**只能看到自己脑补的渲染结果**，与真实输出脱节。

### 6.2 数值自检（推荐）

对工程标注（箭头、星星、文字）做几何无覆盖检查：

```python
# 计算箭头端点到星心距离 vs 星半径
d = ((arrow_end[0]-star[0])**2 + (arrow_end[1]-star[1])**2)**0.5
assert d > STAR_R + safety, f"箭头与星星覆盖：d={d}, 需 > {STAR_R}"
```

点-到-线段最小距离也要算（沿线全程都不能进入星半径内）。

### 6.3 用户红/粉箭头是最高优先级信号

用户在截图上画的红/粉箭头是**最高优先级**的需求信号，必须重新理解需求点的物理含义（如"±0.000 应在哪一行"），**不能继续微调阈值**，要先迁位 / 重看需求。

---

## 7. Self-pitfalls（Claude 推理不完善的坑）

### 7.1 单位混淆

**坑**：把 `shrinkA=14`（point）当作 14 数据像素，导致箭头塌缩成 `>< `。

**对策**：实现工程标注前**显式打印** `L_data_px / L_display_px / L_pt`，所有 shrink/markersize 换算到一致单位再判断会不会塌缩。

### 7.2 居中含义错位

**坑**：用户说"图像主体居中"，我把 image+brackets 一起居中，导致图像偏左 30 px。用户实际要 image 本身居中（brackets 进入右边距）。

**对策**：抽象需求先复述确认 — "图像主体" = image only or image+annotations？

### 7.3 视觉脱节

**坑**：多次声明"已完成"但没裁切+读回检查，结果用户截图标红才发现错位。

**对策**：自检环节强制 `Read` 渲染结果，不能凭 `print("Done.")` 报完成。

### 7.4 阈值反复横跳

**坑**：±0.000 检测从 70%→95%→geom→80%→75% 来回调，每次都在"前一阈值的失败方向"反向调，没系统性看 width_profile。

**对策**：调参类问题先**画分布**（profile/histogram），找天然临界点，再选阈值。

### 7.5 Edit 失败后假设已修

**坑**：Edit 报 "String to replace not found" 时，没立即 Read 确认状态就继续推理，后续判断基于错误前提。

**对策**：Edit 报错 = **必须** Read 当前文件，不要假设"应该已经改了"。

### 7.6 全量重渲 vs 局部重渲

**坑**：用户说"重画 (d)"，我顺手跑了 combined 把 (a)(b)(c)(d) 全重渲。

**对策**：用户指定具体面板时，写一个最小调用脚本只渲那一个，节约时间也减少误改风险。

### 7.7 数据格式假设错误

**坑**：假设 LE Principal 是 float64 → BLOB size 不整除 → NaN；实际是 float32 per element。

**对策**：读 BLOB 前先 query `length(data)` 验证 `% 4 == 0`（float32）vs `% 8 == 0`（float64），不靠假设。

---

## 8. 单 panel 独立 PDF 拆分

| 方案 | 评价 |
|---|---|
| PIL 裁 PDF | 栅格化，投稿质量略差 |
| `bbox_inches=ax.get_tightbbox(...).transformed(...)` | matplotlib 原生矢量裁切，**推荐** |
| 单独 figure 重渲单 panel | 干净，可独立调 figsize；可配合 `show_letter=False`（ADR-0001） |

推荐：

```python
for name, render in panel_specs:
    fig_p = plt.figure(figsize=(8.5/2.54, 8.5/2.54))  # 单栏 85 mm
    ax_p = fig_p.add_axes([0.02, 0.06, 0.96, 0.92])
    render(ax_p, show_letter=False)         # 单 panel 不要字母 (ADR-0001 §5.4)
    fig_p.savefig(PANELS_DIR / f"fig_panel_{name}.pdf", format="pdf")
    plt.close(fig_p)
```

---

## 9. 截图自动化（可选优化）

PrePo 截图视角依赖人工，导致 (a)(c)(d) 经常需重拍调整。可考虑：

- 用 GFE 命令行批量导出固定视角（front/side/3D-iso）
- 或直接从 INP 渲染（matplotlib 3D / pyvista）— 视角、光照、坐标轴朝向完全可控

---

## 10. metadata 嵌入（投稿 PDF）

```python
fig.savefig('fig.pdf', metadata={
    'Title': 'Figure 1 — 4-region structural model',
    'Author': '...',
    'Subject': 'SDEE submission',
    'Keywords': 'SSI, ElCentro, 4-region',
})
```

部分期刊审稿会检 PDF metadata；填一下不亏。

---

## 11. 关键文件命名约定（落地项目共用）

```
scripts/
├── figstyle.py            ← 全局样式 + COLORS + save_fig + scan_overlap +
│                             add_panel_label_and_title  (ADR-0001)
├── layout.py              ← LayoutRegistry + auto_place_text (§7 of STYLE.md)
├── inp_extract.py         ← INP 解析 + 缓存 (inp_cache.npz)
├── gjdy_inp_corr.py       ← gjdy↔INP 交叉验证
├── figN_data.py           ← Stage 1/2 数据提取 → source/*.npz
├── figN_panels.py         ← 单 panel render 函数 (可选拆分)
└── figN_combined.py       ← Stage 3 主入口 → out/figN/figN_combined.{pdf,png,tif}

docs/adr/
└── 0001-panel-label-position.md   ← 项目级 ADR (跨脚本规范)
```

---

## 12. 一句话总结

> 投稿组图 = **几何精确（INP/gjdy 反推，禁视觉量取）** × **affine 像素映射 Y 翻转 + 同步平移所有派生位置** × **单位陷阱清单（point / data-px / display-px / axes-frac）** × **每步必裁切回看 + scan_overlap 后置扫描**。
>
> 最易踩坑：单位混乱、未读回就报完成、Edit 失败后假设已修、阈值反复横跳没看分布。
