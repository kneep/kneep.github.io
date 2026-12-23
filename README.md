# 尼普学种花

默认主题为 Hextra，使用 Git 子模块固定在 `v0.13.0`。初次检出后：

```sh
git submodule update --init --recursive
hugo server
```

使用 Hugo Extended 0.167 或更新版本。生产构建使用 `hugo --minify`；如需检查草稿和预定发布的文章，使用 `hugo server -D -F`。

## 切换主题

- **Hextra**：默认加载 `config/_default/hugo.yaml`。配置中的 `cascade` 仅在 Hextra 下把 `/posts/` 及其文章交给博客模板渲染，不改变文章 URL 或 Markdown。
- **Narrow**：保留原有子模块和独立配置。运行 `hugo server --configDir config/narrow`，或用 `hugo --minify --configDir config/narrow --destination public-narrow` 单独构建。使用父仓库记录的 Narrow 提交，不要用 `git submodule update --remote`；新版 Narrow 的许可配置格式和这份配置不同。
- **Congo**：保留原有子模块，但当前没有维护独立的 Congo 站点配置。要恢复使用，应先按该版本的设置补上配置，而不是用 `--theme congo` 套用 Hextra 的参数。

`layouts/_partials/custom/` 和 `layouts/_partials/scripts/` 中的钩子供 Hextra 使用。公式由 Hugo 生成 HTML，KaTeX 样式与 FlexSearch 脚本由浏览器加载固定版本的 CDN 文件；Hugo 构建不需要请求 CDN。升级 Hugo 或 Hextra 时，检查这两项依赖是否仍与内置渲染器和主题脚本兼容。

## SEO 发布检查

- 在 Google Search Console 验证 `kneep.top`，提交 `https://kneep.top/sitemap.xml`。发布后抽查首页、列表第 2 页和几篇代表文章，确认 Google 选定的 canonical 与页面声明一致。
- 检查实际启用的 GitHub Pages 和 EdgeOne 备用域名。能配置重定向时，把备用域名永久重定向到 `https://kneep.top` 的同一路径；不需要公开的预览域名则应限制访问。不要只用 `robots.txt` 屏蔽备用域名来代替重定向。
- 对图片较多的游记用移动设备或 Lighthouse 检查图片请求和布局偏移。Hextra 构建会为文章资源中的 JPEG、PNG 和 WebP 输出图片尺寸及适用的响应式 WebP 候选，原图仍保留在原 URL。
