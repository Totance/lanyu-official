# 岚隅 LANYU 官方网站使用与部署指南

本网站为「岚隅器物（LANYU）」量身定制的东方极简策展型官方网站，采用 **纯原生 HTML5 + Vanilla CSS + JavaScript** 构建，零外部框架依赖、极速加载，完美兼容微信内置浏览器，并已为**后续出海独立站（DTC）**预留完整架构。

## 目录结构
- `index.html`：单页长卷式策展官网主入口（含完整 SEO & Open Graph 标签）
- `styles.css`：方案 A「深黛暗调首屏 + 宣纸米白正文 + 深黛联名展厅」东方美学视觉系统
- `app.js`：中/英文一键双语切换引擎、CNY/USD 双币种切换、结构化商品库 `PRODUCTS`、收藏袋与预约清单逻辑
- `assets/`：首屏大片、器物展陈图、雕塑工作室纪实图与品牌徽章

## 上线前只需替换的 3 处真实信息
1. **联系方式**：打开 `app.js` 顶部 `SITE_CONFIG`，将 `contactWeChat` 和 `contactEmail` 改为你的真实微信号/企微号和邮箱。
2. **微信二维码**：将你的真实微信视频号/企微二维码图片放入 `assets/wechat-qr.png`，并替换 `index.html` 底部 `#wechatModal` 中的占位图。
3. **真实产品图与定价**：随着你拍摄出实拍大片，直接修改 `app.js` 中的 `PRODUCTS` 数组（每件支持中英文标题、尺寸、文化源流、仪轨、CNY 与 USD 价格）。

## 3 分钟免费上线（绑定 `lanyu.life` 或 `benche.life`）
1. 注册免费 **Cloudflare Pages**（推荐，国内及海外访问均快）或 **Vercel** 账号；
2. 将整个 `lanyu-website` 文件夹直接拖入 Cloudflare Pages 创建静态站点（无需任何构建命令）；
3. 在 Cloudflare Pages 的 Custom Domains 中绑定你的域名（如 `lanyu.life`），自动签发 HTTPS 证书。

## 后续升级海外独立站（DTC）扩展路径
- **轻量化收款（最快 1 天上线）**：在 Stripe 后台为每件作品生成 `Payment Link`，填入 `app.js` 的 `SITE_CONFIG.stripeCheckoutMap`，即可实现海外信用卡 / Apple Pay 一键直付。
- **完整电商后台**：需要多 SKU 库存管理、自动计算国际运费与税费时，可直接将 `PRODUCTS` 数据接入 Shopify Storefront API 或嵌入 Shopify Buy Button，保留当前高审美前端不变。
