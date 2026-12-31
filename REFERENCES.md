# 设计参考与致谢

纹流在设计过程中参考了以下工具的公开功能与交互方式。列名仅用于说明设计背景，不表示合作或背书。实际随成品分发的第三方代码见[第三方声明](THIRD_PARTY_NOTICES.md)。

| 参考 | 关注的设计问题 |
|---|---|
| [SolidVents](https://solidvents.com/zh-CN/) | 点、线和曲线如何控制图案，以及图片半色调和 CAD 输出流程 |
| [GradientsHub · Flow Gradient](https://gradientshub.com/gradient-generator/) | 动态背景的预览、时间轴与输出参数如何分组 |
| [GradientsHub · Mesh Gradient](https://gradientshub.com/tools/mesh-gradient-generator/) | 拖动色点、设置坐标、随机与重排配色 |
| [gradients.sh](https://gradients.sh/mesh-gradient-generator) | 渐变循环与浏览器端视频输出 |
| [Color Designer](https://colordesigner.io/) | 配色工具的扁平布局与控件层级 |

纹流将基础元素与效果分栏，允许独立复用动作文件。颜色与动画只改变视觉呈现。图像明暗和形变可改变加工几何。
