# 交接文档 · Galaxy Birthday Cake

> 供后续会话或协作者接手用。最后更新：2026-12-19

## 一、项目状态

已完成并上线，无需重新登录 GitHub。

- 参考页面：https://zwxll.github.io/galaxy-christmas-tree/
- 本项目线上地址：**https://fadeout1994.github.io/birthday-galaxy/**
- GitHub 仓库：**https://github.com/Fadeout1994/birthday-galaxy**（公开）
- 默认分支：`main`
- 本地仓库目录：`D:\00_claude\261219_fire\birthday-galaxy\site`

## 二、文件结构（2026-12-19 按参考页面架构重构）

```
site/
├── index.html                       # HTML 外壳（<script type="module" crossorigin> + <link css>）
├── assets/index-<hash>.js           # 应用 + Three.js r170 打包（ES module，零外部依赖）
├── assets/index-<hash>.css          # 样式 + Great Vibes 字体 base64 内嵌
├── README.md                        # 项目说明
└── HANDOFF.md                       # 本文件
```

> **WPS 兼容性（2026-12-19 最终修复）**：与参考页面 Galaxy Christmas Tree 完全同构：
> 1. **Three.js r170 打包进 ES module bundle**（同参考：Vite 产物同域加载，零 CDN）；
> 2. **渲染器参数逐项对齐参考**：`antialias:false, alpha:false, depth:true, stencil:false, powerPreference:"high-performance", preserveDrawingBuffer:false`（此前用 `antialias:true, alpha:true`，是部分 WPS/WebView 上 WebGL 上下文创建失败的直接原因）；
> 3. **字体 base64 内嵌进 CSS**，页面零外部网络请求；
> 4. 静态 `<script type="module" crossorigin>` 标签（与参考一致，非动态注入）。
>
> 构建命令：`node build/bundle.mjs`（源码在 `build/src/`，产物写入 `site/`）。改代码改 `build/src/app.js` / `style.css` / `body.html`，然后重建。**不要**提交 `build/` 下的 three.module.min.js 等中间文件。

工作目录里另有预览/测试用的文件（`birthday-galaxy/` 下的 `preview*.png`、`t*.png`、`theme-*.png`、`*.mjs`、`review.html`、`server.log` 等），**不要提交到仓库**。本地预览服务：`python -m http.server 8899`，确认页 `http://127.0.0.1:8899/review.html`。

## 三、已实现功能

- 三层粒子生日蛋糕（约 13000 粒子）、奶油花边、蜡烛火焰、糖粒、漂浮星光，开场星尘汇聚
- 拖拽旋转、滚轮/双指缩放、点击撒星光（点击不会暂停旋转，移动超过 3px 才算拖拽）
- 蛋糕 ↔ 旋臂星系平滑变形（X）
- 粒子烟花秀，最后一发用粒子写出祝福文字
- 祝福编辑：称呼、诗句、烟花文字，本地保存并重播开场
- 12 套配色：蜜桃金、莓果、极光、香槟 + 8 套小米 YU7 车漆灵感配色（宝石绿、钛金属、寒武岩灰、熔岩橙、暮光红、影青、珍珠白、曜石黑）
- 蜡烛火焰在所有配色下强制暖金色
- 3 档画质、Web Audio 生日快乐音乐、标题点击编辑、全屏、快捷键、手机端横向滑动工具栏
- 配色选择、祝福、标题均保存在 localStorage（用 `store` 包装器，禁止直接访问）

## 四、关键代码位置（源码：build/src/）

| 内容 | 文件 |
| --- | --- |
| 样式（含移动端适配 `@media(max-width:720px)`） | `build/src/style.css` |
| 工具栏 / 弹窗 HTML | `build/src/body.html` |
| 全部应用逻辑（配色 `PALETTES`、着色器 `vert`/`frag`、蛋糕/烟花/音乐/交互/主循环） | `build/src/app.js` |
| 渲染器创建（WPS 兼容关键，勿改参数） | `app.js` 顶部 `new THREE.WebGLRenderer(...)` |
| 构建脚本 | `build/bundle.mjs` |

改配色：`PALETTES` 数组，每项 `{name, colors:[4个 hex]}`，顺序决定圆点排列。着色器 `pal()` 按 4 色循环渐变。改完运行 `node build/bundle.mjs` 重新生成 `site/index.html` 与 `site/assets/*`。

## 五、认证与发布流程

GitHub 登录凭证已存于 **Git Credential Manager**（账号 `Fadeout1994`），无需重新登录。如需重新登录：`git credential-manager github login`。

改完代码后发布：

```bash
cd "D:\00_claude\261219_fire\birthday-galaxy\site"
git add -A
git commit -m "描述改动"
git push
```

推送后 GitHub Pages 自动重新部署，通常 1–2 分钟生效。

> 网络提示：当前环境访问 `github.com:443` 的 git 通道会偶发连接重置，但 `api.github.com` 正常。若 `git push` 失败，可改用 GitHub Contents API 提交文件：
> `PUT /repos/<owner>/<repo>/contents/<path>`，请求体含 `message`、`content`（base64）、`branch`；更新已有文件时还要带上该文件的 `sha`。本文件的更新就是这样完成的。线上地址为 `https://fadeout1994.github.io/birthday-galaxy/`（注意：仓库属主是 `Fadeout1994`，但 Pages 域名显示为 `fadeout1994`，这是账户关联账号的显示差异，以实际返回的 `html_url` 为准）。

验证线上：

```bash
curl -s -o /dev/null -w "%{http_code}" https://fadeout1994.github.io/birthday-galaxy/
```

## 六、注意事项

- 页面零外部依赖（Three.js 打包、字体 base64）；禁止改回任何 CDN 外链，WPS/受限 WebView 会拦截导致报错。
- 渲染器参数必须保持与参考页面一致（`antialias:false, alpha:false`），不要改回 `antialias:true/alpha:true`。
- `index.html` 使用 ES module，需经 HTTP(S) 访问（GitHub Pages 或本地 http.server），`file://` 双击打开不可用——参考页面同样如此。
- 自动模式曾拦截过"创建公开仓库"和 Artifact 发布，原因是未明确授权公开可见性；后续创建公开资源需用户明确说"公开"。
- 测试脚本（`*.mjs`）用 CDP 驱动无头 Chrome，端口 9333–9338；偶发 Three.js CDN 加载失败会显示错误遮罩，重跑即可。
- 用户偏好：回复用简体中文；改动前不需要反复确认，做完直接给结果；公开仓库需明确授权。
