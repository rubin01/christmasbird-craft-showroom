# 圣诞鸟整装 · 工艺样板间叙事升级方案 V5

可直接部署到 GitHub Pages 的纯静态页面。

## 部署步骤

### 方式 A：项目子目录（推荐，匹配你的需求 `/圣诞鸟整装-工艺样板间叙事升级方案/`）

1. 新建 GitHub 仓库（建议英文名，如 `christmasbird-craft-showroom`，或直接用中文名）。
2. 把本目录下所有文件（`index.html`、`.nojekyll`、`README.md`）push 到仓库 `main` 分支根目录。
3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch` → Branch 选 `main` / `(root)` → Save。
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/` 即可。

如果仓库名想用中文 `圣诞鸟整装-工艺样板间叙事升级方案`，GitHub 也支持，URL 会是 percent-encoded 形式，但浏览器会自动还原。

### 方式 B：放在已有 Pages 站点的子目录

把 `index.html` 和 `.nojekyll` 放到目标仓库的 `圣诞鸟整装-工艺样板间叙事升级方案/` 子目录，访问 `https://<站点>/圣诞鸟整装-工艺样板间叙事升级方案/`。

## 为什么有 `.nojekyll`

GitHub Pages 默认用 Jekyll 处理站点，会忽略以 `_` 开头的路径，且偶发对非 ASCII 路径处理异常。`.nojekyll` 让 Pages 跳过 Jekyll，直接当纯静态文件托管 —— 对中文目录名更稳。

## 文件清单

- `index.html` —— 单文件方案，所有 CSS / SVG / 交互内联，无任何外部依赖。
- `.nojekyll` —— 空文件，关闭 Jekyll。
- `README.md` —— 本说明。

## 自检结果

- ✅ 无外部 CDN、无 Google Fonts、无远端 JS / CSS
- ✅ 字体走系统 SF Pro / PingFang fallback 栈，离线可读
- ✅ 所有锚点链接为 `#section-id` 相对锚点，子目录部署不受影响
- ✅ 所有图形为内联 SVG / CSS gradient，无图片资源
