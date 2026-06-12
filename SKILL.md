---
name: SDEE 科研绘图
description: SDEE / Engineering Structures / EESD / Bull. Earthquake Eng 等 Elsevier/Springer 土木地震期刊投稿组图全流程 — matplotlib 样式规范 (rcParams 模板、Times New Roman + fonttype 42、字号 5.4-8 pt 层级、mathtext 变量斜体单位正体、千分位逗号、en-dash 范围、600 dpi PDF/TIFF)、panel label (a)/(b)/... 与 title 的标准位置 (ADR-0001 F1：panel 外左上 + title 同行居中，永不遮 panel 内容)、跨面板对齐 (±0.000 红线、H 括号、形心箭头、sharey)、GFE/PrePo 模型截图 + INP/gjdy 数据驱动几何提取与 affine 像素映射 (Y 翻转陷阱)、单位陷阱诊断 (point / data-px / display-px / axes-fraction)、投稿前自检清单。Use when 用 matplotlib 画 SDEE/Engineering Structures 投稿图、调字号字体颜色 caption、放 (a)(b)(c) 字母 / panel title、调 hspace/wspace、拼 4/6 panel 组图、做 INP/gjdy 几何提取 + 截图 affine、修字母遮挡 panel 内容、做投稿前格式检查。
---

# SDEE 科研绘图

> 取代了旧的 `sdee-figure-style` 和 `sdee-publication-figure` 两个 skill — 内容全在这里。

适用：SDEE / Engineering Structures / EESD / Bull. Earthquake Eng / Soil Dyn. Earthq. Eng. 等 Elsevier/Springer 土木地震期刊投稿组图。

---

## Quick start — 90 秒上手

```python
from figstyle import set_pub_style, add_panel_label_and_title, save_fig

set_pub_style()                              # rcParams: Times+STIX, fonttype 42, 600 dpi
fig = plt.figure(figsize=(190/25.4, 120/25.4))    # 190 mm 双栏
gs = fig.add_gridspec(1, 3, left=0.07, right=0.985,
                      top=0.92, bottom=0.10, wspace=0.30)
ax_a = fig.add_subplot(gs[0])
ax_b = fig.add_subplot(gs[1])
ax_c = fig.add_subplot(gs[2])

# ... 画 panel 内容 ...

# panel label + title 用 helper，绝不内置字母 bbox（会遮 panel 内容）
add_panel_label_and_title(ax_a, "a", title=r"$V_s$ profile")
add_panel_label_and_title(ax_b, "b", title=r"$G/G_{\max}$ reduction")
add_panel_label_and_title(ax_c, "c", title=r"Damping ratio $\xi$")

fig.savefig("out.pdf", format="pdf")
fig.savefig("out.tif", format="tiff", pil_kwargs={"compression": "tiff_lzw"})
```

**SDEE panel 图框（必加）**：每个 panel 要有黑色细线矩形边框（0.8pt spines，无刻度），label `(a)` 与 title 在**框外上方**——见 Paper 1 Fig1/Fig3 实例。实现：不要用 `ax.axis('off')`（会藏 spines），用 `set_xticks([])/set_yticks([])` + spines 可见。

**等大框网格（多 panel 比例协调的标准解法，2026-06-12 定标）**：内容宽高比各异的多 panel 图，框若各自贴内容会大小参差。标准做法 = **框填满格子、内容居中、白边吸收差异**（Paper 1 同构）。savefig 前对每个 axes 跑 fit-to-cell：

```python
figW, figH = fig.get_size_inches()
for ax in panels:
    cell = ax.get_subplotspec().get_position(fig)
    ar_cell = (cell.width * figW) / (cell.height * figH)
    x0, x1 = ax.get_xlim(); yb, yt = ax.get_ylim()
    w, h = x1 - x0, abs(yb - yt)
    if w / h < ar_cell:                       # 太窄 → 左右对称加白
        extra = h * ar_cell - w
        ax.set_xlim(x0 - extra/2, x1 + extra/2)
    else:                                     # 太扁 → 上下对称加白
        extra = w / ar_cell - h
        ax.set_ylim(yb + extra/2 * (1 if yb > yt else -1),
                    yt - extra/2 * (1 if yb > yt else -1))
    ax.set_anchor('C')
```

附带前提：**同列 panel 的格子分割比一致**（subgridspec width_ratios 按比例换算，如上排 [1.55,1.0] ↔ 下排 [2.30,1.484]=2.30/1.55），否则相邻框线错位 1-2mm 肉眼可见（audit 实测案例）。fit-to-cell 后每排框等高、框线上下贯通成网格；各图缩放比例由 width_ratios/height_ratios 三组参数集中调。

`add_panel_label_and_title` 默认实现（写进 `figstyle.py`）：

```python
def add_panel_label_and_title(ax, letter, title=None, show_letter=True):
    """SDEE 统一规格 (ADR-0001 / F1)：panel 外左上字母 + 同行居中 title，永不遮挡。"""
    if show_letter:
        ax.text(0.0, 1.02, f"({letter})", transform=ax.transAxes,
                fontsize=8, fontweight="bold", family="serif",
                ha="left", va="bottom")
    if title:
        ax.text(0.5, 1.02, title, transform=ax.transAxes,
                fontsize=8, fontweight="bold", family="serif",
                color="#000000", ha="center", va="bottom")
```

---

## 图后审核闭环（做完图必跑，2026-06-12 增设）

成图保存后，**必须启用一个独立审核 agent**（general-purpose）对成品 PNG 做元素坐标关系审查，与主 agent 交互修正直至收敛。这一步抓主 agent 自己看不见的问题（第一案例 Fig1 实测：主 agent 自检后审核仍抓出 3 critical + 6 minor）。

### 流程

1. 主 agent 保存成图 → spawn 审核 agent，给它成图路径 + 各 panel 内容/注记清单 + 裁切暂存目录（`_panels/_audit_*.png`）。
2. 审核 agent：Read 整图 → PIL 逐 panel 裁切放大 → 像素级量化（文字 bbox、引线端点坐标、内容边距）→ 返回结构化问题清单 `{panel, element, issue, severity: critical|minor, fix}` + 判定 PASS / NEEDS_FIX。
3. 主 agent 按清单改组版脚本重渲染 → **再 spawn 复审 agent**（prompt 附上一轮问题清单，要求逐项 FIXED/NOT_FIXED 复核 + 查新问题）。
4. 循环直至 **PASS（0 critical 且 minor≤2）**。修正必须落在脚本里（可复现），不许手 P 图。

### 审核 agent 检查清单（写进 prompt）

1. 文字-图素重叠：注记是否压在深色/密集纹理区（白描边在浅色区=合格）
2. 文字-文字碰撞：注记间、panel 标题与注记、参数块与比例尺
3. 引线（leader）：终点是否**触及**所指对象（悬空=critical）；是否穿过其他文字；标高/标尺线终点与对应图素的像素偏差（量化报告）
4. panel label/title：外置不遮、无跨 panel 碰撞
5. 元素出界：四边裁切检查（量化 margin）
6. panel 间平衡：大片空白、过度压缩
7. 跨 panel 一致性：同一量的符号/单位/空距写法

### 经验（第一案例 Fig1, 2026-06-12）

- 审核 agent 必须**量化**（引线端点坐标、间隙像素数），不要只看缩略图——85px 的引线悬空在缩略图上看不出来。
- 标高/标尺类标注：审核 agent 可独立用两点标定比例尺反推全部标注位置做线性度交叉验证（Fig1 实测残差 ≤0.3px 才放行）。
- 主 agent 声称"已修"≠修了：复审必须逐项验证（Fig1 第二轮抓出一项"声称已修但坐标只挪了 1/4 距离"）。
- 常见误报要预防：审核自己的裁切窗口越界伪影、缩略图摩尔纹误判为文字——prompt 里提醒对可疑点二次放大。

### 渲染底图杂块清理（云图/网格图美化，Fig1-d 案例沉淀）

对渲染 PNG 上的洞口/透视杂块做"虚拟补齐"时：①被网格黑线切碎的同色大区先 `binary_closing` 桥接再按连通域面积判"保留区/杂块"（直接判面积必误伤——实测大区被切成 634 个碎域）；②填充源色白名单**不得包含杂块自身颜色**（否则就近取色把块填回原色）；③纯色填充会丢网格纹理观感——用**纹理平铺**：积分图搜索无杂块、主色占比最高的方形 tile，镜像（reflect）平铺；④平铺线与原生网格的**断头线违反 FE 网格拓扑**——大补丁（≥2000px）按 bbox 矩形化、矩形全域平铺、沿矩形并集周界描同色 2px 黑线，内外线均终止于周界线（首尾相连），观感=网格加密分区；小补丁直接平铺即可；⑤tile 必须匹配周围网格的**不均匀度**——判据：黑线像素行/列投影变异系数 CV（规则行列网格 ≈3.5、不规则有机网格 ≈0.6），在纯净窗口中选 CV 最低者，否则规则补丁嵌在有机网格里一眼假；⑥板轮廓的真实凹缺与背景连通、`fill_holes` 不会误判为洞——**先对照几何真值再决定填不填**，填了会歪曲轮廓。完整管线固化于 `E:\论文数据源\Figures\Figures2\fig1\_panels\_fill_pipeline.py`，案例解析见 Fig1_解析.md。

---

## 文件索引

| 文件 | 内容 |
|---|---|
| **[STYLE.md](STYLE.md)** | 样式规范：rcParams 模板、字号层级、字体/数字/单位、颜色线宽 zorder、画布 margins、caption 布局、图例文字注释、对数轴、输出 save_fig、投稿前自检清单 |
| **[WORKFLOW.md](WORKFLOW.md)** | 组图工作流：INP/gjdy 数据来源分层、affine 世界→像素映射、跨面板对齐、自省机制（裁切回看）、单位陷阱、self-pitfalls、可优化点 |
| **[ADR-0001-panel-label.md](ADR-0001-panel-label.md)** | Panel label `(a)/(b)/...` 与 title 的位置决策 — F1 (外置左对齐) 取代之前的内置 bbox，因 bbox 会遮图像 panel 内容 |

---

## 何时看哪个文件

- 调字号 / 字体 / 颜色 / caption / 数字格式 / 对数轴 → **STYLE.md**
- 拼 panel / INP-像素对齐 / 单位换算陷阱 / 几何无覆盖检查 / 自省 → **WORKFLOW.md**
- 决定字母 `(a)` 放哪 / 与 title 关系 → **ADR-0001**
- 投稿前检查 → **STYLE.md §9 自检清单**

---

## 一句话总结

> 投稿图 = **样式硬规范（Times+STIX/fonttype 42/600 dpi/5.4-8 pt）** × **几何精确（INP/gjdy 反推，禁止视觉量取）** × **panel label F1（外置不遮）** × **裁切回看自检** × **独立审核 agent 闭环（PASS 才算完成）**。

最易踩坑：单位混乱（point/data-px/display-px/axes-fraction）、未读回就报完成、字母 bbox 遮 panel 内容（已通过 ADR-0001 F1 解决）。
