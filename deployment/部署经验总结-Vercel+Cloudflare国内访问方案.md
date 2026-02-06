# 国内可访问网站部署标准方案
## Vercel + Cloudflare + 自定义域名

**适用场景**：需要在国内访问的静态网站/前端应用
**部署时间**：30-60 分钟（不含 DNS 生效等待时间）
**年度成本**：仅域名费用（50-80 元/年）
**访问速度**：国内快速访问

---

## ✅ 方案优势

| 特性 | 说明 |
|------|------|
| ✅ 国内可访问 | 绕过 Vercel 在国内被墙的问题 |
| ✅ 完全免费 | Vercel + Cloudflare 都有免费计划 |
| ✅ HTTPS 自动 | 自动配置 SSL 证书 |
| ✅ 自动部署 | 推送代码到 GitHub 自动更新 |
| ✅ 访问快速 | Vercel 自带 CDN，Cloudflare DNS 加速 |
| ✅ 无需服务器 | 纯静态托管，无服务器成本 |

---

## 📋 前置准备清单

### 必需品
- [ ] GitHub 账号（免费）
- [ ] 自定义域名（50-80 元/年）

### 可选但推荐
- [ ] 阿里云/腾讯云账号（购买域名）
- [ ] Cloudflare 账号（免费）

---

## 🚀 部署流程（分步详解）

### 第一阶段：准备代码（5 分钟）

#### 1. 项目根目录创建 `vercel.json`

```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/dist/$1"
    }
  ]
}
```

#### 2. 推送代码到 GitHub

```bash
git add .
git commit -m "准备部署"
git push origin main
```

---

### 第二阶段：Vercel 部署（5 分钟）

#### 1. 登录 Vercel
- 访问：https://vercel.com
- 使用 GitHub 账号登录

#### 2. 导入项目
- 点击 **"Add New"** → **"Project"**
- 从 GitHub 选择仓库
- 点击 **"Import"**

#### 3. 配置项目（自动检测）
```
Framework: Vite（或其他）
Build Command: npm run build
Output Directory: dist
```

#### 4. 部署
- 点击 **"Deploy"**
- 等待 1-2 分钟
- 获得测试域名：`xxx.vercel.app`

**✅ 此时你的网站已经上线，但国内无法访问**

---

### 第三阶段：配置域名（10 分钟）

#### 1. 购买域名（如果没有）
- **推荐**：阿里云万网、腾讯云 DNSPod
- **选择**：`.com` 域名（50-80 元/年）
- **搜索**：喜欢的域名并购买

#### 2. 在 Vercel 添加域名
- 进入项目 → **Settings** → **Domains**
- 输入域名：`www.yourdomain.com`
- 点击 **"Add"**
- **记录 Vercel 显示的 IP 地址**（通常是 `76.76.21.21`）

---

### 第四阶段：Cloudflare 配置（10 分钟）

#### 1. 添加站点到 Cloudflare
- 访问：https://dash.cloudflare.com
- 登录/注册账号
- 点击 **"Add a Site"**
- 输入域名：`yourdomain.com`
- 选择 **"Free"** 计划

#### 2. 配置 DNS 记录
⚠️ **关键步骤**：

添加以下记录：
```
Type: A
Name: www
IPv4 address: 76.76.21.21 (或 Vercel 给的 IP)
Proxy status: 🔘 DNS only (灰色云朵，重要！)
TTL: Auto
```

**重要提示**：
- ✅ 云朵必须是**灰色** 🔘 (DNS only)
- ❌ 不能是**橙色** ☁️ (Proxied)
- 原因：Vercel 自带 CDN，橙色云朵会干扰功能

#### 3. 获取 Nameservers
- Cloudflare 会显示两个 nameserver：
  ```
  xxx.ns.cloudflare.com
  yyy.ns.cloudflare.com
  ```
- **复制这两个地址**

---

### 第五阶段：修改域名 DNS（5 分钟）

#### 如果域名在阿里云：

1. **访问**：https://dc.console.aliyun.com
2. **找到域名** → 点击 **"管理"**
3. **点击** **"DNS 修改"** 或 **"修改 DNS 服务器"**
4. **删除旧的 DNS 服务器**
5. **添加新的**：
   ```
   xxx.ns.cloudflare.com
   yyy.ns.cloudflare.com
   ```
6. **保存** 并验证手机号

#### 如果域名在腾讯云：
1. 访问腾讯云 DNS 控制台
2. 找到域名 → DNS 管理
3. 修改 NS 服务器为 Cloudflare 提供的

#### 如果域名在 Cloudflare Registrar：
- 已经自动配置好，无需修改

---

### 第六阶段：等待生效（2-24 小时）

#### 等待期间

**你需要等待**：
- ⏱ DNS 修改传播：10 分钟 - 24 小时
- 📧 Cloudflare 会发邮件通知激活
- ✅ 邮件标题类似："Your website on Cloudflare is now active"

**你可以**：
- 继续使用 Vercel 测试域名（需要 VPN）
- 每隔 1 小时检查一次状态
- 用工具检查：https://dnschecker.org

#### 验证方法

1. **检查 Cloudflare 状态**
   - 访问 Cloudflare Dashboard
   - 确认站点显示 **"Active"** ✅

2. **检查 Vercel 状态**
   - 访问 Vercel → Settings → Domains
   - 确认显示 **"Valid Configuration"** ✅

3. **测试访问**
   - 打开浏览器
   - 访问：`https://www.yourdomain.com`
   - ✅ 成功打开 = 完成！

---

## 🔄 以后更新网站（超级简单）

### 代码更新流程

```bash
# 1. 修改代码

# 2. 提交到 GitHub
git add .
git commit -m "更新功能"
git push origin main

# 3. 等待 Vercel 自动部署（1-2 分钟）
# 4. 完成！网站自动更新
```

**完全自动化**，无需手动操作！

---

## 📊 成本明细

| 项目 | 价格 | 说明 |
|------|------|------|
| 域名（.com）| 50-80 元/年 | 阿里云/腾讯云 |
| Vercel Hosting | 免费 | Hobby 计划 |
| Cloudflare | 免费 | 免费计划 |
| **总计** | **50-80 元/年** | 仅域名费用 |

---

## ⚠️ 重要注意事项

### 1. DNS 配置关键点

**必须使用灰色云朵 🔘 (DNS only)**

❌ **错误配置**：
```
Proxy: ☁️ Proxied (橙色云朵)
```
会导致：Vercel 功能异常，国内访问问题

✅ **正确配置**：
```
Proxy: 🔘 DNS only (灰色云朵)
```

**原因**：
- Vercel 自带 CDN，不需要 Cloudflare 代理
- Cloudflare 只负责 DNS 解析
- 灰色云朵 = 仅 DNS，不干扰 Vercel

### 2. 域名选择建议

**推荐**：
- ✅ `.com` - 最通用，便宜（50-80 元/年）
- ✅ `.net` - 次选（50-70 元/年）
- ⚠️ `.cn` - 需要实名认证（30-50 元/年）

### 3. 常见问题

**Q: DNS 修改多久生效？**
A: 10 分钟到 24 小时，通常 2-4 小时

**Q: 必须用 www 前缀吗？**
A: 推荐使用，可避免根域名限制

**Q: Vercel 免费限制？**
A: Hobby 计划：无限带宽、无限请求、100GB 构建/月

**Q: 国内访问速度？**
A: 很快，Vercel 有全球 CDN

---

## 🎯 适用项目类型

✅ **完美适用**：
- Vue/React/Angular 单页应用
- 静态网站
- 文档站点
- 落地页
- 博客
- 产品展示页

❌ **不适用**：
- 需要后端 API 的应用（需要单独部署后端）
- 需要服务器端渲染 SSR 的复杂应用（需要额外配置）

---

## 📝 快速检查清单

部署前检查：
- [ ] 代码已推送到 GitHub
- [ ] 已创建 vercel.json
- [ ] 已购买域名

部署时检查：
- [ ] Vercel 部署成功
- [ ] Vercel 添加了自定义域名
- [ ] Cloudflare 添加了正确的 DNS 记录
- [ ] DNS 记录是 A 类型，IP 地址正确
- [ ] 云朵是灰色（DNS only）
- [ ] 域名 DNS 服务器已修改为 Cloudflare

部署后验证：
- [ ] Cloudflare 显示 Active
- [ ] Vercel 显示 Valid Configuration
- [ ] 浏览器能访问自定义域名
- [ ] 国内网络能正常访问

---

## 🚀 下次部署新项目

按照这个清单，10 分钟就能完成配置（不含 DNS 生效时间）：

1. ✅ 代码推 GitHub
2. ✅ Vercel 导入项目
3. ✅ Vercel 添加域名
4. ✅ Cloudflare 添加 A 记录（灰色云朵）
5. ✅ 修改域名 NS 为 Cloudflare
6. ✅ 等待 DNS 生效
7. ✅ 完成！

---

## 📞 遇到问题？

### DNS 不生效
- 等待时间不够（最多 48 小时）
- 用 dnschecker.org 检查全球状态

### Vercel Invalid Configuration
- DNS 记录配置错误
- 检查 Type、Name、IP 地址
- 确认云朵是灰色

### 国内访问慢
- 检查是否使用了灰色云朵
- 橙色云朵会干扰 Vercel CDN

### SSL 证书问题
- Cloudflare SSL 设置为 "Full (strict)"
- 等待证书自动生成（几分钟）

---

**方案已验证** ✅
**实际案例**：https://www.aiye666.online
**部署时间**：2025-02-04
**状态**：正常运行，国内可访问

---

## 📚 相关资源

- Vercel 文档：https://vercel.com/docs
- Cloudflare 文档：https://developers.cloudflare.com
- DNS 检查工具：https://dnschecker.org

---

**最后更新**：2025-02-04
**适用范围**：所有需要在国内访问的静态网站
