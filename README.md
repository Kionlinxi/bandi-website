# Bandi 官网（静态站点）

纯静态页面，无需构建：`index.html` + `assets/`。

## 本地预览
直接双击 `index.html`，或在本目录运行 `python3 -m http.server 8000` 后打开 http://localhost:8000

## 上线前要改的
- 申请按钮链接：搜索 `#apply`（导航、首屏、页尾按钮），替换为真实申请表地址；同时删除页尾的「[申请表链接]」占位文字。
- 自定义域名：在 GitHub Pages 设置里填写域名，并在 DNS 添加 CNAME 记录。

## GitHub Pages
把本目录内容放到仓库根目录（或 `docs/`），在 Settings → Pages 选择对应分支和目录即可。`.nojekyll` 已包含。
