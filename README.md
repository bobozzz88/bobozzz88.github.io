# 🦞 王钦圣的博客 - 部署指南

> 这是你的专属博客网站！跟着下面的步骤操作，10分钟就能上线！

---

## 📁 博客文件结构

```
blog/
├── index.html      # 首页（文章列表）
├── about.html      # 关于页面
├── style.css      # 博客样式
└── articles/      # 文章文件夹
    └── welcome.html  # 第一篇文章
```

---

## 🚀 部署步骤（只需要5步！）

### 第1步：注册 GitHub 账号

1. 打开 https://github.com
2. 点击 "Sign up" 注册账号
3. 记住你的用户名（比如 `wangqinsheng`）

### 第2步：创建博客仓库

1. 登录 GitHub 后，点击右上角 "+" → "New repository"
2. 仓库名称填写：`你的用户名.github.io`
   - 例如：`wangqinsheng.github.io`
3. 选择 **Public**
4. 点击 "Create repository"

### 第3步：上传博客文件

1. 进入刚创建的仓库
2. 点击 " uploading an existing file"
3. 把 `blog` 文件夹里的所有文件拖进去
4. 点击 "Commit changes"

### 第4步：修改博客信息

在本地修改 `index.html` 文件里的配置：

```javascript
// 找到这段代码，修改成你的信息
const config = {
    name: '王钦圣',           // 改成你的名字
    description: '记录学习、生活和思考',
    github: '你的GitHub用户名'   // 改成你的GitHub用户名
};
```

### 第5步：访问你的博客！

打开浏览器，访问：`https://你的用户名.github.io`

例如：`https://wangqinsheng.github.io`

---

## ✏️ 如何写新文章

1. 在 `articles` 文件夹新建一个 HTML 文件，比如 `my-first-post.html`
2. 复制下面的模板：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>文章标题 - 王钦圣的博客</title>
    <link rel="stylesheet" href="../style.css">
</head>
<body>
    <header>
        <nav>
            <a href="../index.html">🏠 首页</a>
            <a href="../about.html">👤 关于</a>
        </nav>
        <button onclick="toggleTheme()">🌓</button>
    </header>
    <main>
        <article class="post">
            <h1>你的文章标题</h1>
            <p class="date">📅 2026-03-12</p>
            <div class="content">
                <p>在这里写你的文章内容...</p>
            </div>
        </article>
    </main>
    <footer>
        <p>© 2026 王钦圣的博客</p>
    </footer>
    <script>
        function toggleTheme() {
            document.body.classList.toggle('dark');
            localStorage.setItem('theme', document.body.classList.contains('dark') ? 'dark' : 'light');
        }
        if (localStorage.getItem('theme') === 'dark' || 
            (!localStorage.getItem('theme') && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.body.classList.add('dark');
        }
    </script>
</body>
</html>
```

3. 修改 `index.html` 里的文章列表，添加新文章：

```javascript
const articles = [
    {
        title: '我的第一篇文章',
        date: '2026-03-13',
        excerpt: '文章简介...',
        url: 'articles/my-first-post.html'
    },
    // 之前的文章...
];
```

4. 重新上传到 GitHub！

---

## 🎨 自定义修改

### 修改博客名字
打开 `index.html`，找到 `<title>王钦圣的博客</title>` 改成你想要的标题。

### 修改关于页面
打开 `about.html`，修改里面的个人信息。

### 修改样式
打开 `style.css`，可以修改：
- 主题颜色：`--accent-color: #007acc;`
- 背景颜色：`--bg-color: #f5f5f5;`
- 字体大小等

---

## ❓ 常见问题

**Q: 博客打开是404怎么办？**
A: 等1-2分钟，GitHub Pages 需要时间部署。刷新几次试试。

**Q: 想换域名怎么办？**
A: 在仓库设置 → Pages → Custom domain 可以添加你自己的域名。

**Q: 不会写HTML怎么办？**
A: 照着我的模板复制就行，只需要改文字内容！

---

## 📞 需要帮助？

遇到问题随时问我！🦞

---

*祝你博客之旅愉快！*
