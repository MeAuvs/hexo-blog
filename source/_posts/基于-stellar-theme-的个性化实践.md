---
title: 基于 stellar-theme 的个性化实践
date: 2025-07-04 14:11:55
tags:
cover: https://meauv.oss-cn-beijing.aliyuncs.com/img/20250704171617897.jpg # 必选
poster: # 海报（可选，全图封面卡片）
  headline: 基于 stellar-theme 的个性化实践 # 必选
  color: 标题颜色 # 可选，默认为跟随主题的动态颜色 # white,red...
banner: https://meauv.oss-cn-beijing.aliyuncs.com/img/20250704171617897.jpg
---

---
使用 NPM 安装 Stellar 后如何修改字体样式？
---

在使用 Hexo 构建博客并安装 Stellar 主题的过程中，如果你使用了如下命令：

```swift
npm i hexo-theme-stellar
```

你可能会发现一个问题：

在 <code>themes/</code> 文件夹下看不到 Stellar 主题的文件，无法直接修改模板或 CSS ，这是因为通过 NPM 安装主题的方式会将主题文件存放在项目的 <code>node_modules/</code> 文件夹中，而不是 <code>themes/</code> 下。

以 Stellar 为例，实际路径是：<code>node_modules/hexo-theme-stellar/</code>

这种结构的好处是可以轻松升级主题，但缺点是无法直接修改主题文件（否则更新时改动就会被覆盖），因此，我们需要采用 Hexo 官方推荐的方式，用 <code>_config.stellar.yml</code> 来“注入”我们自己的样式，而不是直接改源码。

{% quot el:h5 步骤一：添加自定义 CSS 文件 %}

在你的博客根目录下，进入 <code>source/css/</code> 文件夹，新建一个名为 <code>custom.css</code> 的文件。

📁 路径结构为：<code>your-blog/source/css/custom.css</code>

如果你没有 <code>css/</code> 文件夹，请手动新建。

然后在 <code>custom.css</code> 中写入你想应用的字体，例如：

```swift
@font-face {
  font-family: 'MyCustomFont';
  src: url('/fonts/xxx.woff2') format('woff2');
  font-weight: normal;
  font-style: normal;
  }
body {
  font-family: 'MyCustomFont', sans-serif;
  }
```

你也可以根据需要设置标题、正文、代码块等元素的字体。

{% quot el:h5 步骤二：配置 _config.stellar.yml 文件 %}

在博客根目录下，找到名为 <code>_config.stellar.yml</code> 的文件（注意不是 <code>_config.yml</code>）。

在这个配置文件的末尾添加以下内容：

```swift
inject:
  head:
    - <link rel="stylesheet" href="/css/custom.css">
```

这样，Stellar 会在生成页面时自动在 <code>head</code> 中引入你的自定义 CSS。

{% quot el:h5 步骤三：生成博客预览效果 %}

在命令行中依次输入：

```swift
hexo clean
hexo g
hexo s
```

打开浏览器访问 <code>http://localhost:4000</code>，你应该可以看到字体已生效。

{% emp 通过 _config.stellar.yml 中的 inject 配置，我们无需修改主题源码，就可以优雅地为 Hexo Stellar 添加自定义样式。这种方式不仅安全，也利于后续主题更新维护。 %}

<br>
<br>

---
为顶部栏添加 ‘作者头像’
---

<br>
{% blockquote %}
当我把左右两侧的边栏删掉后，没有跳转其他页面的按钮时我就盯上了原 theme 的顶部栏，将顶部栏重新定义，设置为：主页、微语、关于 三大部分，但是当我修改之后又发现因为顶部栏整体宽度是很宽的，修改顶部栏宽度后很不美观，我便决定再添加一些东西 ———— 作者头像
{% endblockquote %}
<br>
<br>
步骤一：修改导航栏 EJS 文件
找到 layout/_partial/main/navbar/nav_tabs_blog.ejs，将导航栏结构调整如下：

<br>
<br>

---
为顶栏按钮文字加入 ‘颤抖’ 动效
---

当鼠标悬停在顶部导航栏的“主页、微语、关于”三个按钮的文字上时，按钮文字会出现轻微的“颤抖”动画效果，用以提升交互趣味性和视觉动感。

由于我只希望按钮文字部分颤抖，而不是整个按钮块，所以需要将按钮文字用 span 标签包裹，便于单独为文字添加动画，再使用 CSS3 的 @keyframes 定义一个“左右小幅度抖动”的动画（如 shake），并通过 hover 伪类在鼠标悬停时触发动画。注意只针对顶部栏的按钮文字生效，要避免影响其他地方的链接或按钮。

{% quot el:h5 步骤一：修改导航栏按钮 HTML 结构 %}

找到顶部栏按钮的渲染文件（如 layout/_partial/main/navbar/nav_tabs_blog.ejs），将每个按钮的文字用 span 标签包裹。例如：

```swift
<nav class="post" style="display:flex;gap:1rem;justify-content:center;width:100%">
  <a href="/"><span>主页</span></a>
  <a href="/note/"><span>微语</span></a>
  <a href="/about/"><span>关于</span></a>
</nav>
```

{% quot el:h5 步骤二：添加 CSS 动画 %}

在自定义样式文件（如 source/css/_custom.styl）中，添加如下内容：

```swift
// 让按钮文字成为内联块，便于动画
.navbar .post a span
  display: inline-block
  transition: transform 0.1s
// 定义 shake 颤抖动画
@keyframes shake
  0%   { transform: translateX(0) }
  20%  { transform: translateX(-2px) }
  40%  { transform: translateX(2px) }
  60%  { transform: translateX(-2px) }
  80%  { transform: translateX(2px) }
  100% { transform: translateX(0) }
// 悬停时触发动画
.navbar .post a:hover span
  animation: shake 0.3s
```

这样，鼠标悬停在按钮时，只有文字部分会左右轻微抖动，按钮背景和边框不会跟随抖动，并且不影响其他链接。。动画持续时间为 0.3 秒，每次悬停都会重新触发。