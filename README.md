# Lead Gate (MVP)

这是第一周“让系统面对真实世界”的最小版本：一个静态网页，包含高门槛入口 + 资格筛选表单 + 自动通过/拒绝与报价（72h有效）。

## 部署（Vercel）
1. 把本文件夹推到 GitHub 仓库
2. 在 Vercel New Project 导入该仓库
3. Framework 选 `Other`
4. Build Command 留空
5. Output Directory 填 `.`
6. Deploy

## 本地测试
直接双击 `index.html` 或用任意静态服务：
```bash
python3 -m http.server 8080
```
然后打开 http://localhost:8080
