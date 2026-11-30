# 研途 2027｜考研倒计时 + 每日任务管理

纯静态 PWA，无构建步骤、无 Node、无 CDN。上传整个目录即可部署。

## 文件树

```text
index.html / styles.css / app.js / storage.js / sw.js / manifest.webmanifest
icons/icon-192.png / icons/icon-512.png / icons/apple-touch-icon.png
offline.html / README.md
```

## 部署

### A. GitHub Pages

```bash
git init
git add .
git commit -m "feat: launch kaoyan 2027 pwa"
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```

打开仓库 Settings → Pages，Source 选择 Deploy from a branch，分支选 `main` 和 `/ (root)`，保存后访问 `https://用户名.github.io/仓库名/`。

### B. Cloudflare Pages 或 Vercel

连接 GitHub 仓库，Framework 选择 None，输出目录填写 `/`，直接部署，平台会分配可分享域名。

### C. 国内静态托管

腾讯云 COS 或阿里云 OSS 创建存储桶，上传整个目录，开启静态网站托管，默认首页设为 `index.html`。

必须是 HTTPS 才能安装成桌面应用，以上平台默认提供 HTTPS。使用平台自带域名无需备案，自己绑定域名并挂国内服务器需要备案。

## 数据、备份与迁移

所有数据保存在本机浏览器 `localStorage`，统一 key 前缀为 `kq27_`，数据带 `version` 字段并支持迁移。换手机不会自动同步，请在“我的”导出 JSON，再在新设备导入。导入会保留完整任务、专注、复习与设置数据。浏览器清理站点数据前请先备份。

## 常见问题

- 微信里打不开：微信内置浏览器会提示“右上角 → 在浏览器打开”，请用系统浏览器访问。
- 装不到桌面：确认使用 HTTPS，先正常打开页面，再在浏览器菜单中选择“添加到主屏幕”。iOS Safari 需要通过分享菜单添加，安卓 Chrome 使用“安装应用”。
- 数据丢了怎么救：检查是否换了浏览器或清理了站点数据，优先导入此前导出的 JSON。不同设备数据彼此独立。

## 验收建议

用手机 4G 打开线上 URL，确认首屏可交互。添加到主屏幕后关闭网络再打开，确认页面仍可进入。手动修改系统时间到 2027-12-19 14:10，可看到“正在考：外国语”。

## 下一步可加功能（按投入产出比）

1. 复习卡片与艾宾浩斯提醒完整交互。
2. 模考记录与趋势折线图。
3. 周重点、每日复盘与快捷键。
4. 图表 PNG 导出与分享海报。
5. Web Push 或原生通知适配。

## 升级为账号、多端同步的最小改造

保留 `index.html`、`styles.css` 和主要渲染逻辑，在 `storage.js` 增加 `apiClient`，把 `loadState/saveState/exportJSON/importJSON` 接到后端 REST 接口。新增登录页或登录弹窗，增加 `POST /auth/login`、`POST /auth/register`、`GET /state`、`PUT /state`、`POST /backup` 接口。后端用用户 ID 隔离状态，服务端保存 schema version 和更新时间，客户端启动时拉取云端状态并在保存时做防抖同步。`sw.js` 继续缓存静态壳，数据同步依赖网络并保留本地离线队列。
