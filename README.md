# Leoweb Network 网站

单页静态站，纯 HTML/CSS/JS，无构建步骤。深蓝底 + 液态玻璃，中文界面。

## 页面
- 首页：Hero、三层节点、Wallet/Points、闲鱼兑换说明
- 价格：2027 四档 Basic / Standard / Premium / Super，月付/年付/一次性切换
- Store：账号 / 礼品卡 / 虚拟卡，ⓔ 为 Leoweb Extra，购买按钮占位（登录后下单 / 闲鱼购买）
- 登录 / 注册：邮箱密码，注册后邮箱验证
- 仪表盘：侧栏 仪表盘/套餐/节点/流量/Store/邀请/工单/订单/设置；钱包、Points、兑换码、订阅占位

## 上线前必做
1. 填 Supabase anon key：`index.html` 顶部 `SUPABASE_ANON_KEY`（Dashboard → Project Settings → API Keys → anon public）。
   未填时全站演示模式，仪表盘显示演示数据并标注。
2. Supabase Auth 设置站点 URL 与重定向 URL 为正式域名，否则邮箱验证链接跳错。
3. 订阅链接、闲鱼商品链接、下单与工单提交为占位，待后端接好再填；不要把真实节点凭据或订阅链接写进前端。

## 本地预览
```bash
cd leoweb-site && python3 -m http.server 8000
# 打开 http://localhost:8000
```
直接双击 index.html 也能看（hash 路由），但登录请求建议走本地服务器。

## GitHub Pages
仓库名 `leoweb22.github.io`（组织 leoweb22 下），把本目录文件放仓库根目录，Settings → Pages 选 main 分支根目录。
