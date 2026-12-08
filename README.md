# hello-tingting

一个私人圣诞礼物页：会散的 WebGL 星河圣诞树，星云里飘着 57 张真实聊天截图，
点开任意一张就在手机上看成"文字在左、照片在右"的分栏。零依赖、零打包，纯静态。

## 打开方式
推到自己账号后 Pages 地址是 `https://<你的用户名>.github.io/hello-tingting/`。
页面已加 `noindex` 与 `robots.txt`，但仍建议只把链接发给要送的人。

## 来源与授权（请读完这一段）
- **树的渲染移植自 <https://github.com/zwxll/galaxy-christmas-tree>。** 该仓库没有 LICENSE 文件，
  按 GitHub 的默认规则即"保留所有权利"。本仓库里的 `assets/tree-gl.js` 是它的 WebGL2 衍生移植，
  公开托管仅用于**非商业的私人礼物页**，不视为获得再分发授权。
  若原作者认为不妥，开个 issue 或直接说明，我会在收到后立刻删除该文件并下线本站——这一条是本站的明确承诺。
- 其余代码（`index.html`、`content.js`）为本站原创，同样仅个人非商业使用；照片不构成任何授权。
- **页面里的照片是我与亲友的真实聊天/游戏截图，属私人内容。** 它们能被看到这个网址的人看到，
  但不代表任何人有转载、爬取、二次发布的权利。

## 第三方素材
- 字体：Ma Shan Zheng（马善政毛笔楷书）、Dancing Script，取自 Google Fonts，
  均为 SIL Open Font License 1.1；为体积做了子集化后随页分发，详见 `FONTS-NOTICE.md`。
- `assets/audio/bgm.mp3`：用 ffmpeg 本地合成的柔和圣诞风和弦占位音，不含任何第三方录音或采样。

## 目录
    index.html            单文件引擎（含内联样式与主循环）
    content.js            文案与照片清单（日期、编号）
    assets/tree-gl.js     WebGL2 树运行时（tools/port_tree.py 生成的产物）
    assets/photos/pNN.webp  57 张照片（按需流送，常驻上限 24 张）
    assets/fonts/*.woff2  子集化字体
    assets/audio/bgm.mp3  合成占位音

照片编号与原文件的对账表**不在**发布包里（`assets/photos/MANIFEST.json` 含原始文件名，
只在本地工作目录里）。

生成于 2026-12-08，由 `tools/make_publish.py` 打包。
