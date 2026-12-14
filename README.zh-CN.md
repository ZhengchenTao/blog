# 陶政辰的博客

[English](README.md) | 简体中文

个人博客源码，基于 [Hugo](https://gohugo.io/) 和 [hugo-theme-stack](https://github.com/CaiJimmy/hugo-theme-stack)。

线上地址：<https://blog.zhengchentao.win/>

## 内容

- `content/posts/`：文章
- `content/about/`：关于页
- `content/search/`：站内搜索页和已发布文章的 JSON 索引
- `assets/`：自定义样式和图片
- `themes/stack/`：主题 submodule

文章日期只写 `YYYY-MM-DD` 时，Hugo 按北京时间（`Asia/Shanghai`）当天零点计算发布时间。未来日期的文章会被跳过，到期后需要重新构建并部署。

默认可以直接写 `$15–$20` 这样的美元金额。需要排版公式时，在该文章的 front matter 中设置 `math: true` 启用 KaTeX。若同一篇文章也包含美元金额，用反引号包住金额，避免被当成公式。

## 说明

这是个人博客仓库，主要用于同步文章源码和站点配置。线上站点以发布后的内容为准。

## License

* 文章内容：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh)
* 主题：见 `themes/stack/` 自身 license
