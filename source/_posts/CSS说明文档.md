---
title: CSS 说明文档
categories: 前端开发
date: 2026-12-01 14:20:00
tags: [css, 样式, 布局, 前端, 笔记]
---

# CSS 说明文档

本文是一份 **CSS（层叠样式表）说明/技术笔记**，面向刚开始接触 CSS 或需要快速回顾的读者，梳理语法、选择器、层叠与优先级、盒模型、布局、响应式与常见工程实践。

> 说明：本文是通用 CSS 说明，不是某个具体项目的样式模块文档。

## 1. CSS 是什么

CSS（Cascading Style Sheets，层叠样式表）用来**描述文档的呈现方式**：颜色、字体、间距、尺寸、布局与动画。它与 HTML（结构）、JavaScript（行为）一并构成网页的三层。

一句话心智模型：**HTML 是"内容是什么"，CSS 是"长什么样"，JS 是"怎么动"。**

## 2. 语法与引入方式

一条规则 = **选择器 + 声明块**：

```css
/* 选择器 { 属性: 值; 属性: 值; } */
.card {
  color: #333;
  padding: 16px;
}
```

引入方式从优到劣：

- **外链**（推荐）：`<link rel="stylesheet" href="style.css">`，可缓存、可复用。
- **内嵌**：`<style>` 标签。
- **行内**：`style="..."`，优先级高、难维护，尽量不用。

## 3. 选择器

| 选择器 | 写法 | 含义 |
|--------|------|------|
| 类型 | `p` | 所有 `<p>` |
| 类 | `.card` | `class="card"` 的元素 |
| ID | `#main` | `id="main"` 的元素（唯一） |
| 属性 | `[type="text"]` | 带该属性的元素 |
| 后代 | `.card p` | `.card` 内的所有 `p` |
| 子代 | `.card > p` | `.card` 的直接子 `p` |
| 伪类 | `:hover`、`:nth-child(2)` | 特定状态/位置 |
| 伪元素 | `::before`、`::after` | 生成的子元素 |

实践：**优先用类选择器**，保持扁平、可复用；少用 ID 选择器（优先级过高）。

## 4. 层叠与优先级

同一个元素被多条规则命中时，按以下顺序决定胜负：

1. **重要性**：`!important` > 普通声明（`!important` 应尽量避免）。
2. **来源/层**：作者样式 > 浏览器默认；`@layer` 可显式分层。
3. **优先级（specificity）**：`(行内, ID, 类/属性/伪类, 元素/伪元素)` 逐位比较，例如
   - `#id` = (0,1,0,0)
   - `.class` = (0,0,1,0)
   - `p` = (0,0,0,1)
   - `.card p` = (0,0,1,1)
4. **书写顺序**：优先级相同时，**后写的胜出**（同源同重要性）。

> 继承：可继承属性（`color`、`font-*`、`line-height`…）会从父级传给子级；不可继承的（`margin`、`padding`、`border`…）不会。

## 5. 盒模型

每个元素都是一个**盒子**：`content → padding → border → margin`。

- **标准盒模型**（默认）：`width`/`height` 只指 **content**。
- **边框盒模型**：`box-sizing: border-box` 下，`width`/`height` 含 **content + padding + border**，更符合直觉。

```css
*, *::before, *::after { box-sizing: border-box; }
```

常见实践：**全局 `border-box`**，避免"加了 padding 就撑破宽度"的问题。

## 6. 布局

### 6.1 常规流

块级元素自上而下、占满一行；行内元素从左到右、随文字换行。`display` 决定参与哪种格式化上下文（`block` / `inline` / `inline-block` / `flex` / `grid` / `none`）。

### 6.2 Flex（一维）

适合"一行或一列的排列与对齐"：

```css
.row {
  display: flex;
  justify-content: space-between; /* 主轴对齐 */
  align-items: center;            /* 交叉轴对齐 */
  gap: 12px;                      /* 间距，优于手动 margin */
}
```

### 6.3 Grid（二维）

适合"行列同时控制"的版式：

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

经验：**一维用 Flex，二维用 Grid**；`gap` 优先于 `margin` 做间距。

## 7. 定位

`position` 取值：

- `static`：默认，参与常规流。
- `relative`：相对自身原位置偏移，仍占位。
- `absolute`：相对**最近的已定位祖先**偏移，脱离常规流。
- `fixed`：相对视口固定。
- `sticky`：滚动到阈值前正常、之后"粘住"。

注意：`absolute`/`fixed` 会脱离文档流，可能造成高度塌陷，通常配合 `relative` 的父容器使用。

## 8. 单位与颜色

- **绝对单位**：`px`（最常用）。
- **相对单位**：`em`（相对父级字号）、`rem`（相对根字号，推荐）、`%`、`vw/vh`（视口比例）、`ch`。
- **现代颜色**：`#rrggbb`、`rgb()/rgba()`、`hsl()/hsla()`、`oklch()`；`currentColor` 取当前文字色。
- 建议：**间距/字号用 `rem`**，布局尺寸用 `%`/`fr`，边框等细微处用 `px`。

## 9. 响应式

- **视口声明**（移动端必需）：`<meta name="viewport" content="width=device-width, initial-scale=1">`。
- **媒体查询**：

```css
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
```

- **移动优先**：先写小屏样式，再用 `min-width` 逐级增强。
- 容器查询（`@container`）可按**父容器**尺寸响应，适合组件级自适应。

## 10. 常见坑与最佳实践

1. **优先级战争**：到处 `!important` 或超长选择器 ⇒ 改用**类 + 层（`@layer`）**管理。
2. **忘记 `border-box`**：`padding` 撑破宽度。
3. **用 `float` 做整体布局** ⇒ 用 **Flex/Grid**。
4. **用 `margin` 堆间距** ⇒ 用 **`gap`**，并注意**外边距合并**（相邻块级 margin 会折叠取较大者）。
5. **直接改全局样式**：容易波及其它页面；**新需求优先加"专属类名/变量"**，不要动通用选择器。
6. **颜色/尺寸硬编码**：改用 **CSS 变量**（`--color-primary: #3b82f6;`）集中管理。
7. **忽略无障碍**：保证对比度、`:focus-visible` 可见，别用 `outline: none` 一刀切。

## 11. 小结

CSS 的核心心智模型可以概括为三句话：

- **盒子与流**：一切皆盒子，先按常规流排，再按需 Flex/Grid/定位；
- **层叠与优先级**：谁生效由"重要性 → 来源 → 优先级 → 顺序"逐级决定，**保持选择器扁平**最省事；
- **相对与响应**：用相对单位和媒体查询让布局自适应，而非为每种屏幕写死像素。

把这三句话记住，再按上面的章节逐块深入，基本就覆盖了 CSS 的入门到进阶主线。
