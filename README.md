# sd-tag-editor

轻量的 Stable Diffusion 标签编辑器（Vue 3 + Vite）。

目的：为 Stable Diffusion 提供一个本地化的、基于 CSV 的标签（tag）挑选、加权和复制工具，支持通用/画师/角色三类标签、权重调整、符号分层和拖拽排序。

主要特性
- 支持从项目根目录 `tags/` 中读取 CSV（开发环境）或从 `public/tags/` 读取（生产静态部署）。
- 兼容 Danbooru 风格的 6 列 CSV：`tag,category,post_count,aliases,is_locked,antecedent_alias`，也能容忍没有表头的老式 CSV（只要每行至少包含 `tag,category,post_count`）。
- 分页（每页 30 条）、搜索、页码跳转、按 `post_count` 过滤（全局最小阈值）。
- 选择多标签、拖拽重排、为单个标签设置权重（默认 1，步进 0.1）和符号加权（可多层的 `()` 或 `{}`），复制时将按顺序输出。

快速开始（开发）
```bash
# 安装依赖并启动开发服务器
npm install
npm run dev
```

打开浏览器访问 `http://localhost:5173`（终端会显示实际端口）。

如何放置你的标签文件
- 开发时（推荐调试与本地使用）：把 CSV 放到项目根的 `tags/` 目录（即仓库根下的 `tags/`），开发服务器会通过内置中间件自动枚举并提供 `/tags/_list` 与 `/tags/<name>.csv` 两个接口供前端读取。中间件会：
	- 优先识别含有标准表头的 CSV（`tag,category,post_count,aliases,is_locked,antecedent_alias`）；
	- 若 CSV 为无表头格式，也会尝试基于首条数据行（检查 `category` 和 `post_count` 是否为数字）判定并包含该文件；
	- 如果目录下没有任何符合条件的文件，前端将回退到 `public/tags/list.json` 中列出的示例文件。

- 生产部署（静态主机）：构建后不含开发中间件，建议将需要在生产读取的 CSV 放到 `public/tags/`，并确保 `public/tags/list.json` 列出这些文件名，或者由你的服务器提供与开发中间件等效的静态接口。
