# Zhengchen's Blog

English | [简体中文](README.zh-CN.md)

Personal blog source, built with [Hugo](https://gohugo.io/) and [hugo-theme-stack](https://github.com/CaiJimmy/hugo-theme-stack).

Live at <https://blog.zhengchentao.win/>.

## Content

- `content/posts/`: posts
- `content/about/`: about page
- `content/search/`: search page and JSON index of published posts
- `assets/`: custom styles and images
- `themes/stack/`: theme submodule

Hugo interprets a post date written as `YYYY-MM-DD` as midnight in `Asia/Shanghai`. It skips future posts, so rebuild and deploy once their publication date arrives.

Dollar amounts such as `$15–$20` display as plain text by default. For posts with equations, set `math: true` in the front matter to enable KaTeX. In those posts, wrap prices in backticks to keep them literal.

## Notes

This is a personal blog repository, mainly used to sync post sources and site configuration. The live site is the canonical published version.

## License

* Post content: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
* Theme: see `themes/stack/` for its own license
