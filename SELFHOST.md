# 自托管仓库方案（国内访问友好）

目标：一个**不依赖 GitHub、国内网络能流畅访问、能存 Markdown 收藏库**的 Git 服务。

---

## 主推：Gitea

**为什么是它**

| 维度 | 表现 |
| --- | --- |
| 资源占用 | 单二进制，空载约 100–200MB 内存，1 核 1G 小机器能跑 |
| 部署难度 | 一条 Docker 命令，或直接跑二进制 |
| 国内访问 | 部署在国内 VPS 或家里 NAS，走本地网络，不经过境外链路 |
| 功能 | 仓库、Issue、PR、Wiki、Markdown 渲染、Webhook、Actions（有限） |
| 兼容性 | 用法和 GitHub 几乎一致，`git clone` / `push` 直接可用 |
| 架构支持 | x86、ARM 都有，树莓派、群晖、威联通都能装 |

### Docker 部署

```bash
docker run -d --name gitea \
  -p 3000:3000 -p 222:22 \
  -v /your/path/gitea:/data \
  -v /etc/timezone:/etc/timezone:ro \
  -v /etc/localtime:/etc/localtime:ro \
  --restart always \
  gitea/gitea:latest
```

启动后浏览器打开 `http://服务器IP:3000`，首次进入是安装向导，数据库选内置 SQLite 即可，不用额外装 MySQL。

### 配合反向代理（可选）

想用域名 + HTTPS，前面挂一层 Nginx：

```nginx
server {
    listen 443 ssl;
    server_name git.example.com;

    ssl_certificate     /path/fullchain.pem;
    ssl_certificate_key /path/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 国内部署的现实约束

- **域名备案**：服务器在国内、用域名对外提供 Web 服务，需要 ICP 备案。不备案会被拦截。
- **不想备案**：直接用 `IP:端口` 访问，或只在内网/组网内使用。
- **不想买服务器**：家里 NAS 装 Docker 版 Gitea，配 frp / Tailscale / ZeroTier 做内网穿透，外面也能访问。

---

## 备选一：Forgejo

Gitea 的社区分支，由非营利组织维护，治理更开放。功能、部署方式、资源占用基本一致。介意 Gitea 商业化路线的可以选它，Docker 镜像 `codeberg.org/forgejo/forgejo`。

---

## 备选二：Gitee（码云）

**不想自己运维的话，这是最省事的选择。**

- 国内托管，访问速度稳定，不需要备案（用平台域名）
- 免费版支持私有仓库、Markdown 渲染、Issue、Wiki
- 缺点：不是自托管，数据在第三方；免费版有仓库容量和协作人数限制

适合「只想要一个国内能顺畅打开的 Git 仓库，不想折腾服务器」的场景。

---

## 备选三：纯笔记形态（如果重点是「中文解读」而非「仓库」）

如果你的核心诉求是**读和整理**，而不是版本管理，可以看：

- **思源笔记 SiYuan** —— 国产开源，中文原生，Docker 可自托管，支持本地优先 + WebDAV/S3 同步。做项目笔记和中文解读体验比 Git 仓库好。
- **Memos** —— 极轻量的自托管笔记流，适合碎片记录。

但这两个不适合「按分类维护结构化收藏库 + 版本追踪」，所以如果你要的是可 clone、可 diff、可分享的收藏仓库，还是选 Gitea。

---

## 我的建议

**如果你已经有 NAS 或一台闲置小主机** → 装 Gitea，数据完全自己掌握，访问速度只取决于局域网或你的宽带。

**如果你没有服务器、也不想折腾** → 先用 Gitee 建一个仓库，把本目录的 Markdown 推上去，等以后有机器了再迁到 Gitea（`git remote set-url` 换个地址就行，历史记录都在）。

**迁移成本**：Git 仓库迁移几乎为零，所以先选省事的那条路，不用一步到位。
