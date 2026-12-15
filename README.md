# Twikoo on Cloudflare Workers

Twikoo 评论系统的 Cloudflare Workers 部署（基于官方 [twikoojs/twikoo-cloudflare](https://github.com/twikoojs/twikoo-cloudflare) 适配器），通过 GitHub Actions 实现推送即自动部署。

## 架构

- **前端**：你的博客中引入 `twikoo.js`，`envId` 填本 Worker 的 `https://` 地址
- **后端**：Cloudflare Worker `twikoo-cloudflare`
- **数据库**：Cloudflare D1（数据库名 `twikoo`），首次部署自动建表
- **CI/CD**：GitHub Actions，推送到 `main` 分支自动部署

## 一次性配置

### 1. Cloudflare 侧

1. 打开 Cloudflare 控制台 → **My Profile → API Tokens**，创建一个自定义 Token，权限至少包含：
   - `Workers Scripts` → `Edit`
   - `D1` → `Edit`
   - `Account Settings` → `Read`（用于读取 Account ID，可选）
2. 在 **Workers & Pages → D1** 创建数据库，名称填 `twikoo`，复制它的 **Database ID**。
3. 记下 **Account ID**（Console 右侧栏或 URL 中可见）。

### 2. GitHub 侧

在仓库 `Settings → Secrets and variables → Actions → New repository secret` 添加：

| Secret | 说明 |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | 上一步创建的 API Token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Account ID |
| `D1_DATABASE_ID` | D1 数据库 `twikoo` 的 Database ID |

### 3. 触发部署

向 `main` 分支 push（或在 Actions 页手动运行 `Deploy Twikoo to Cloudflare`）即可。部署完成后日志会输出 Worker 地址：

```
https://twikoo-cloudflare.<你的用户名>.workers.dev
```

浏览器访问该地址，若看到 `Twikoo 云函数运行正常` 即部署成功。这个地址（含 `https://`）就是前端的 `envId`。

> 中国大陆访问 `*.workers.dev` 可能被 DNS 污染。建议给 Worker 绑定自定义域名，并使用该域名作为 `envId`。

## 前端接入

在博客中引入 Twikoo 并初始化：

```html
<script src="https://cdn.jsdelivr.net/npm/twikoo@1.6.44/dist/twikoo.all.min.js"></script>
<script>
  twikoo.init({
    envId: 'https://twikoo-cloudflare.<你的用户名>.workers.dev',
    el: '#tcomment'
  })
</script>
```

## 可选：开启 R2 图片上传

默认未绑定 R2，图片上传功能不可用，评论功能不受影响。如需开启：

1. 创建 R2 Bucket（例如 `twikoo`），并为其配置自定义域名或 `r2.dev` 公开访问地址。
2. 在 `wrangler.toml` 中增加：

```toml
[[r2_buckets]]
binding = "R2"
bucket_name = "twikoo"

[vars]
R2_PUBLIC_URL = "https://你的R2公开域名"
```

3. 提交并推送，GitHub Actions 会自动应用新配置。

## 已知限制

- 不支持 Akismet、腾讯云内容审核、IP 属地解析
- 不支持 SMTP 直连，邮件通知请使用 SendGrid / MailChannels / Resend
- 同一页面的 URL 请保持统一的结尾斜杠形式，否则评论可能被拆成两处

详见[官方说明](https://github.com/twikoojs/twikoo-cloudflare#known-limitations)。
