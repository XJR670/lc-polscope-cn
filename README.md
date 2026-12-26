# LC-PolScope 门户（静态镜像）

这是 `lc-polscope-cn.app.workbuddy.host` 上 LC-PolScope 门户网站的静态镜像，页面内容与功能保持原样。

## 与原站不同的地方（仅技术实现）

- Google Fonts（Inter / Outfit / Fira Code）改为仓库内自托管：`lc-polscope/fonts.css` 与 `lc-polscope/fonts/`。
- MathJax 3.2.2 由 jsDelivr CDN 改为仓库内自托管：`vendor/mathjax/es5/`。
- 托管在 GitHub Pages，不再依赖 WorkBuddy 的 sharecode 分享链接与登录 Cookie。

原站的 HTML 页面、CSS 样式、JS 交互与 PDF 附件内容未做修改。

第三方资源的许可：MathJax 为 Apache-2.0（见 `vendor/mathjax/LICENSE`）；Google Fonts 字体为 SIL Open Font License 1.1。
