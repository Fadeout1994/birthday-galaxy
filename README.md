# 🎂 Galaxy Birthday Cake · 星河生日蛋糕

一个生日主题的 3D 粒子互动网页，参考 [Galaxy Christmas Tree](https://zwxll.github.io/galaxy-christmas-tree/) 的交互与粒子效果重新设计。

## 效果

- **粒子生日蛋糕**：约 13000 个粒子组成三层蛋糕、奶油花边、蜡烛火焰、糖粒与漂浮星光，开场从四周星尘汇聚成形
- **互动**：拖拽旋转、滚轮缩放、点击撒星光、自动旋转暂停、视角重置、全屏
- **星云散开**：蛋糕与旋臂星系之间平滑变形
- **烟花**：连续粒子烟花，最后一发在夜空中用粒子写出祝福文字
- **祝福编辑**：自定义称呼、祝福诗句和烟花文字，保存后重播开场，内容保存在浏览器本地
- **12 套配色**：蜜桃金、莓果、极光、香槟，以及 8 套小米 YU7 车漆灵感配色（宝石绿、钛金属、寒武岩灰、熔岩橙、暮光红、影青、珍珠白、曜石黑）
- **更多**：三档画质、生日快乐音乐（Web Audio 合成）、标题点击编辑、手机端适配

## 操作

| 操作 | 功能 |
| --- | --- |
| 拖拽 | 旋转 |
| 滚轮 / 双指 | 缩放 |
| 点击画布 | 撒星光 |
| Space | 暂停 / 继续旋转 |
| X | 切换蛋糕 / 星云 |
| I | 重播开场 |
| R | 重置视角 |
| F | 全屏 |
| M | 音乐 |
| H | 收起 / 展开工具栏 |

## 运行

直接用浏览器打开 `index.html` 即可。**无任何外部依赖**（Three.js 打包进 JS、字体 base64 内嵌），可完全离线运行，与参考页面 Galaxy Christmas Tree 同架构，在 WPS 内置浏览器等受限 WebView 中同样可用。

> 注意：`index.html` 使用 ES module + 相对路径，需通过 HTTP(S) 访问（GitHub Pages 或本地 `python -m http.server`），直接双击 `file://` 打开会被浏览器 CORS 限制拦下 —— 这一点与参考页面一致。

## 技术

- Three.js r170（与参考页面同版本，打包进 `assets/index-*.js`，零外部 CDN）
- 渲染器参数与参考页面逐项一致：`antialias:false, alpha:false, depth:true, stencil:false, powerPreference:"high-performance"`
- Great Vibes 字体（base64 内嵌，零外部请求）
- 自定义 GLSL 粒子着色器
- Web Audio API
- 纯 HTML / CSS / ES Module，无运行时依赖

## 文件结构

```
index.html                    # HTML 外壳（与参考页面同构）
assets/index-<hash>.js        # 应用 + Three.js r170（打包，~700KB）
assets/index-<hash>.css       # 样式 + 内嵌字体
```
