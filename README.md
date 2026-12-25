# 韩语学习展厅 

纯静态单文件网页应用（无需构建、无需安装任何依赖），解压后直接上传即可部署到 **GitHub Pages**。

## 包含内容
- **`index.html`**：完整学习站主页面，包含：
  - **4 大美术馆海报风入口**：首尔大学韩国语（钴蓝）、TOPIK 考试（朱红）、维他命韩语（芥末黄）、世宗大王 Beginner 1（森林绿）
  - **156 个 Google Drive 直读/直听条目**：涵盖 85 份 PDF、68 首 MP3、2 份 PPTX、1 份 TXT（按需懒加载预览框，不卡顿）
  - **完整交互学习功能**：前后翻页（支持键盘方向键与手机滑动）、目录抽屉、学习进度条、紫色下划线自由跨段批注引擎、「我的批注」跳转管理面板、导出含全部批注的独立 HTML、重点收藏夹、全站搜索（支持搜页面内容与全部文件名）、可折叠答案与综合自测
- **`.nojekyll`**：空文件，用于让 GitHub Pages 跳过 Jekyll 处理，直接原样发布静态网页。
- **`README.md`**：本部署说明文件。

---

## 新手 3 分钟部署到 GitHub Pages

1. **登录 GitHub 并创建仓库**
   - 打开 [GitHub](https://github.com) 并登录账号，点击右上角 **`+`** → **`New repository`**。
   - 填写一个仓库名（例如 `korean-learning-hub`）。
   - 可见性选择 **`Public`（公开）**（GitHub 免费版 Pages 需要公开仓库）。
   - **不要**勾选 "Add a README file"，直接点击 **`Create repository`**。

2. **上传文件**
   - 进入新建的空仓库后，点击页面提示中的 **`uploading an existing file`**。
   - 解压本压缩包，将 **`index.html`**、**`.nojekyll`** 和 **`README.md`** 三个文件一起拖入上传框。
   - 等上传完成后，滑到页面底部点击绿色按钮 **`Commit changes`**。

3. **开启 GitHub Pages**
   - 点击仓库顶部的 **`Settings`** → 左侧菜单选择 **`Pages`**。
   - 在 **Build and deployment** → **Branch** 下拉菜单中，选择 **`main`**，文件夹保持 **`/ (root)`**，点击 **`Save`**。
   - 等待约 1～2 分钟并刷新页面，顶部就会显示你的网站地址：
     `https://<你的GitHub用户名>.github.io/<仓库名>/`

---

## 使用提醒
- **Google Drive 页内预览需登录账号**：站内嵌入的 PDF / PPTX / TXT / MP3 通过 Google Drive 官方预览地址加载，打开时请确保当前浏览器**已登录拥有这些文件权限的 Google 账号**。如遇空白或提示无权限，可点击预览框右上角的「新窗口打开 Drive 原文件」。
- **批注保存范围**：所有紫色下划线批注、收藏与阅读进度保存在当前浏览器、当前域名（`localStorage`）中。换设备或换浏览器前，请点击页面右上角的导出功能，下载**「含全部批注的独立 HTML」**作为备份。
- **批注适用页面**：紫色下划线自由文字批注适用于站内所有精读 HTML 文本页；受浏览器跨域限制，无法直接在 Google Drive PDF 嵌入框内部选中文字添加批注。
