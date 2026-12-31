# GitHub Pages 发布步骤

本包包含两个内容完全相同的网页应用文件：index.html（供 GitHub Pages 站点根地址直接打开）和 TexRill.html（作品文件，下载后使用此名称），以及相关文档。网页使用系统字体，运行所需的脚本和图片已嵌入。无需 npm、构建命令或后端。

## 首次上线

1. 打开 [ceetanglab/texrill](https://github.com/ceetanglab/texrill)。本包已包含 MIT 许可证，创建仓库时无需再次生成 LICENSE。公开仓库的文件可以被访问和查看。
2. 打开 TexRill-2.0-GitHub 文件夹，将其中的 TexRill.html、index.html、LICENSE 和 Markdown 文档上传到仓库根目录。确认 TexRill.html、index.html 与 README.md 同级。不要只上传 ZIP，也不要多套一层文件夹。
3. 确认发布分支名称。进入 Settings → Pages，在 Build and deployment 里选择 Deploy from a branch，选择 main 或实际使用的分支，目录选择 / (root)，保存。
4. 等待部署完成，访问 https://ceetanglab.github.io/texrill/ 即可直接打开应用（由 index.html 提供），也可访问 https://ceetanglab.github.io/texrill/TexRill.html 。请使用 HTTPS 测试视频导出。
5. 打开网页，检查帮助、语言切换、图片导入、导出 PNG 和短视频。刷新后确认草稿恢复。更换域名或设备前先备份工程。

## 验证应用内 GitHub 入口

打开「关于纹流」，点击 GitHub ↗，应在新标签页打开 [ceetanglab/texrill](https://github.com/ceetanglab/texrill)。如仓库迁移，请更新 TexRill.html 中的 githubUrl。

## 更新与回退

上线前审阅 LICENSE、署名、公开邮箱和二维码。保留上一版发布文件，更新时同步替换 TexRill.html、index.html（两者内容必须一致）和相关说明。若遇问题可恢复上一版提交。单文件中的前端逻辑在浏览器里可见，切勿嵌入密钥、内部资料或用户工程。

[GitHub Pages 官方配置指南](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [GitHub 仓库许可说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
