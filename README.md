# 我的个人博客 (My Blog)

这是一个基于纯 HTML 和 CSS 的静态博客项目。

## 📁 项目结构

- `index.html`: 博客首页，展示文章列表。
- `styles.css`: 网站的样式文件，定义了布局和配色。
- `post1.html`: 第一篇博客文章的示例页面。

## 🚀 如何部署到 GitHub Pages

1. **登录 GitHub**
   打开 [github.com](https://github.com/) 并登录你的账号。

2. **创建新仓库 (Repository)**
   - 点击右上角的 `+` 号，选择 "New repository"。
   - 仓库名称 (Repository name) 填写 `my-blog` (或者 `你的用户名.github.io`)。
   - 勾选 "Public" (公开)。
   - 点击 "Create repository"。

3. **上传文件**
   - 在新创建的仓库页面，点击 "uploading an existing file"。
   - 将本项目文件夹中的 `index.html`, `styles.css`, `post1.html` 等文件拖拽上传。
   - 填写提交信息 (Commit changes)，点击 "Commit changes"。

4. **开启 GitHub Pages**
   - 进入仓库的 **Settings** (设置) 页面。
   - 在左侧菜单找到 **Pages**。
   - 在 **Build and deployment** 下的 **Branch** 选项中，选择 `main` (或 `master`) 分支，文件夹选择 `/ (root)`。
   - 点击 **Save** (保存)。

5. **访问你的博客**
   - 等待几分钟后，刷新页面，你会看到顶部显示 "Your site is live at..."。
   - 点击链接即可访问你的个人博客！

## 📝 如何写新文章

1. 复制 `post1.html` 文件，重命名为 `post2.html`。
2. 修改其中的标题和内容。
3. 在 `index.html` 的列表中添加一个新的 `<article>` 卡片，链接指向 `post2.html`。
