# Bandi 产品官网

## 文件说明
- `index.html` + `assets/`：正式网站，上传到任何静态托管（GitHub Pages / Vercel / Netlify / 自己的服务器）即可。
- `Bandi-官网-单文件.html`：图片已全部内嵌的单文件版，双击就能在浏览器打开，适合发给别人预览。
- `.nojekyll`：GitHub Pages 用，保留即可。

## 上线前要做
- 页面里所有「申请 Mac 试用」按钮目前跳到页尾（`#apply`）。拿到申请表链接后，把 `index.html` 里的 `href="#apply"` 全部替换成表单链接。
- 第三方 AI 平台 logo 用于说明兼容性，正式发布前请确认商标使用规范。
