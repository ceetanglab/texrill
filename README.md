# 纹流 TexRill 2.0

**在浏览器中设计参数化纹理，制作循环动画，导出矢量图与 CAD 实体。**

[造型食堂](https://www.ceetang.com/) 出品 · 中文 / English · 支持离线使用

[GitHub 仓库](https://github.com/ceetanglab/texrill) · [使用说明 / User guide](使用说明.md) · [授权条款](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md) · [设计参考](REFERENCES.md) · [部署指南](DEPLOY.md)

## 开始使用

下载 [TexRill.html](TexRill.html) 的原始文件，用新版 Chrome 或 Edge 打开（仓库中的 index.html 与它内容相同，供 Pages 站点根地址直接打开应用）。无需安装插件、创建账号或启动服务器。GitHub 文件预览只显示代码，请下载文件或访问在线版 https://ceetanglab.github.io/texrill/TexRill.html 。

1. 左侧选择三角形，设置元素大小、画布和边界。
2. 右侧选择排列和形变，拖动画布上的控制点。也可以在「图像」中用图片明暗生成纹理。
3. 进入「色彩 → 网格」，拖动色点。想制作动态纹理，可选「动画 → 仅自转 → 播放」。
4. 用「下载工程」保留可编辑的 JSON。顶部「导出」生成静态文件，视频从动画面板导出。

## 输出格式

| 用途 | 文件 | 说明 |
|---|---|---|
| 平面设计 | SVG、PNG | 支持图案填色，也可单独输出渐变 PNG |
| 二维加工 | DXF | 静态几何轮廓，单位为毫米 |
| 三维建模 | STP | 通孔板或独立柱体，色彩与动画不改变几何 |
| 循环动画 | WebM | 24 帧/秒，无声，导出一个完整周期 |
| 继续编辑 | JSON | 工程和动作使用不同的文件，请从对应入口载入 |

## 开源许可

纹流的原创代码和随附文档采用 [MIT License](LICENSE)。欢迎自由使用、修改、二次开发、部署、商用和再分发，包括销售软件副本。修改后的代码无需公开。

分发软件副本或其实质性部分时，请保留版权声明和 MIT 许可全文。单文件 TexRill.html 已内嵌声明。第三方组件沿用[各自的许可](THIRD_PARTY_NOTICES.md)。仅使用纹流生成自己的图案或视频，无需在作品上标注纹流。

本仓库提供可直接阅读、编辑和运行的单文件版本。用文本编辑器打开 TexRill.html 即可查看 HTML、CSS 和 JavaScript。

## 数据与反馈

图片与工程在浏览器内处理。草稿、作品库与偏好使用浏览器存储，换设备或清理数据前请先备份。工程 JSON 和嵌入工程的 SVG 可能包含原图，分享前请检查。网站托管和外部链接由相应服务提供，下载 HTML 后可离线工作。

点击「关于纹流 → 帮助与反馈」，或发送邮件至 [ceetang1@163.com](mailto:ceetang1@163.com)。请附版本、浏览器、复现步骤和截图，并移除敏感内容。

## English

TexRill is a browser-based parametric texture editor by Ceetang. Download the raw HTML and open it locally in Chrome or Edge. Switch to English with **EN** beside the theme button. Use **Export** for static files and **Motion** for WebM loops. Back up projects before clearing browser data.

The single-file app and its original documentation are available under the [MIT License](LICENSE). You may modify, self-host, redistribute and sell copies. Keep the copyright and license notices when distributing copies or substantial portions. See [third-party notices](THIRD_PARTY_NOTICES.md).
