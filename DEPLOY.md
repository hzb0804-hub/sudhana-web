# 部署说明 — 把《善才童子参访记》放到免费托管，拿到手机可直接打开的网址

本项目零依赖、单进程，`node server.js` 即可运行，端口读 `process.env.PORT`
（托管平台会自动注入）。部署流水线与《浄土双六》独立站相同：**先推 GitHub，
Render 以 Public Git Repository 方式连接，之后每次更新手动触发部署**。

游戏存档存在玩家自己设备的浏览器 `localStorage` 里，服务器不存任何状态：
服务休眠、重启、重新部署都不影响玩家的存档；同一台手机同一个浏览器打开
即续行，换设备可用游戏内「导出存档文件／存档码」迁移。

## 准备：推上 GitHub

1. 在 github.com 登录，新建一个空仓库（如 `sudhana-web`，不要勾选 README）。
2. 在本项目目录执行：
   ```bash
   cd sudhana-web
   git init && git add . && git commit -m "善才童子参访记独立网站版"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/sudhana-web.git
   git push -u origin main
   ```

## Render 部署（Public Git Repository 方式）

1. 打开 https://render.com 并登录。
2. Dashboard → **New +** → **Web Service** → 选 **Public Git Repository**，
   填上一步的仓库地址（`https://github.com/<你的用户名>/sudhana-web`）。
3. 设置：
   - **Runtime**：Node
   - **Build Command**：留空（零依赖，无需构建；若必填就填 `echo ok`）
   - **Start Command**：`node server.js`
   - **Instance Type**：Free
4. 点 **Create Web Service**，等部署完成，页面顶部会给出形如
   `https://sudhana-web.onrender.com` 的网址——手机浏览器直接打开就能玩。

**注意：Public Git Repository 方式不会自动部署。** 之后每次改完代码、
推上 GitHub 后，要到 Render 该服务的页面点 **Manual Deploy →
Deploy latest commit**，等部署完成再刷新网址确认。

**免费档限制（务必知道）：**
- 无访问约 15 分钟后服务**休眠**，下一次打开要等约 30–60 秒唤醒，属正常现象。
- 免费档每月有运行时长上限，用完当月停服，次月恢复。
- 玩家存档在各自浏览器里，不受休眠/重启影响。

## 部署后检查清单

- [ ] 手机浏览器（不登录任何账号）打开网址，能看到开始画面与游戏标题
- [ ] 点「启程参访」能进入游戏，方向键/虚拟键可移动
- [ ] 玩一小段后关掉页面重开，开始画面出现「继续行程」，点入进度无误
- [ ] 笔记本「存档」页存入帖位一，刷新页面后帖位仍在

## 本地自测（部署前可跑）

```bash
npm test   # 语法校验 + 服务器冒烟 + 存档往返实测
```
