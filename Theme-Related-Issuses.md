# Overview

# Issues and Fix

## 文章右侧目录组件添加滚动条

- [FEATURE] Table of Contents (TOC) Scrollbar · Issue #783 · dillonzq/LoveIt: <https://github.com/dillonzq/LoveIt/issues/783>

> This can be _kinda_ fixed with `_custom.scss`:
> 
> Of course this does impose a max height, making it bad on large screens etc, but it seems okay on my 1920x1080.

```css
#TableOfContents {
  overflow-y: scroll;
  max-height: 500px;
}
```