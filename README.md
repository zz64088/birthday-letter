# 生日快乐 · 给今天的你

二〇二六年十二月十二日，一封写给他的生日信。

单文件静态网页，无构建步骤、无框架依赖。

## 线上地址

**https://birthday-letter-25na.onrender.com**

托管在 Render Static Site（免费版），推送到 `main` 自动重新部署。

## 结构

```
site/index.html            页面本体（HTML + 内联 CSS + 原生 JS）
.github/workflows/pages.yml GitHub Pages 工作流（备用，需在仓库 Settings → Pages 启用）
```

## 内容

- 封面：肖像「月洞门」+ 生日快乐
- 壹 · 今天
- 贰 · 三件小事（身体 / 事业 / 心情）
- 叁 · 一封信（信纸质感 + 落款日期）
- 肆 · 一盏灯（点击点亮蜡烛，暖光铺满屏幕）
- 落款：朱印「生日快乐」+ 岁岁平安

## 本地预览

直接用浏览器打开 `site/index.html` 即可。

## 部署

- **Render**：New → Static Site → 选本仓库 → Branch `main`、Build Command 留空、Publish Directory `site`。
- **GitHub Pages**：仓库 Settings → Pages → Source 选 GitHub Actions，工作流会自动部署到 `zz64088.github.io/birthday-letter/`。

> 页面已加 `noindex`，不会被搜索引擎收录。
