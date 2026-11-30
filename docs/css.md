# CSS 说明文档

本文简述本项目样式体系的组织方式与常用约定，帮助快速定位与修改样式。

## 1. 概述

- 项目为 **Hexo 静态博客**，样式集中在当前主题 `themes/anzhiyu/source/css`。
- 样式使用 **Stylus**（`.styl`）编写，由 `hexo-renderer-stylus` 编译；`_extra` 下另有一批普通 `.css` 覆盖文件。
- 修改样式请遵循“**现状组织 + 本文约定**”，不要引入与主题风格冲突的写法。

## 2. 目录组织

入口为 `index.styl`，按顺序 `@import` 各分组：

```
themes/anzhiyu/source/css/
├── index.styl            # 唯一入口，按序导入下列分组
├── var.styl              # $ 编译期变量集中定义
├── _global/              # 全局样式、工具类、mixin、图标
├── _highlight/           # 代码高亮
├── _page/                # 各页面样式
├── _layout/              # 页面布局区块（导航、分页等）
├── _tags/                # 文章标签插件
├── _mode/                # 明暗模式
├── _search/              # 搜索（按配置条件引入）
├── _third-party/         # 第三方样式（含 normalize）
└── _extra/               # 额外样式（多为普通 .css）
```

导入顺序（见 `index.styl`）：
`_third-party/normalize` → `var` → `_global/*` → `_highlight` → `_page/*` → `_layout/*` → `_tags/*` → `_mode/*` → `_third-party/*` → `_extra/**/*.css`。
新增样式文件应放入对应职责目录，并按需在 `index.styl` 注册导入。

## 3. 样式变量

分两类：

**（1）编译期变量（Stylus，`$` 前缀）** — 集中在 `var.styl`：

- 颜色：`$theme-color`、`$theme-dark-color`、`$theme-link-color` 等。
- 字体：`$font-family`、`$font-size`、`$code-font-family`。
- 常用：`$card-bg`、`$body-bg`。
- 多数默认值来自 `hexo-config(...)`，可在主题 `_config.yml` 中覆盖。

**（2）运行时变量（CSS 自定义属性，`--anzhiyu-*` 为主）** — 在 `_global/index.styl` 的 `:root` 定义：

- 例：`--anzhiyu-main`、`--anzhiyu-card-bg`、`--anzhiyu-radius`、`--global-font-size`。
- 通过 `[data-theme="light"|"dark"]` 与 `+schemeLight()` / `+schemeDark()` 切换主题色。
- 需要在运行时（脚本、内联样式）动态调整的值，用此类变量。

## 4. 命名规范

- 组件类名以 **kebab-case** 为主，如 `post-content`、`post-meta`。
- 部分沿用 **BEM** 风格 `block__elem`，如 `post-copyright__author_name`。
- 自研组件的工具类使用 **camelCase**，如 `cardHover`、`imgHover`、`postImgHover`。
- 自定义 CSS 变量统一加 `anzhiyu-` 前缀。
- 说明：主题为第三方，命名并非严格统一；新增代码请优先就近遵循所在文件的既有风格。

## 5. 常用类

| 类名 | 作用 |
| --- | --- |
| `.is-center` | 文本/元素水平居中 |
| `.pull-left` / `.pull-right` | 左/右浮动 |
| `.cardHover` / `.imgHover` | 卡片 / 图片悬浮动效 |
| `.limit-one-line` | 单行截断省略 |
| `.limit-more-line` | 多行截断省略 |
| `.fontbold` | 加粗 |
| `.time_hidden` | 隐藏时间显示 |
| `.anzhiyufont` / `.fontawesomeIcon` | 主题字体图标基类 |

## 6. 响应式

统一使用 `_global/function.styl` 中的断点 mixin，按屏幕最大宽度生效：

- `maxWidth500()` / `maxWidth600()` / `maxWidth768()` / `maxWidth900()` / `maxWidth1200()` / `maxWidth1400()`
- 最小宽度：`minWidth768()` / `minWidth901()`

其中 `maxWidth768()`（`max-width: 768px`）最常用。用法：

```stylus
.foo
  color: $font-color
  +maxWidth768()
    display: none
```

## 7. 构建

样式随 `hexo generate` 自动编译，无需单独构建步骤；`css_prefix` 开启时会额外引入 `nib`。修改后本地重新生成即可预览。
