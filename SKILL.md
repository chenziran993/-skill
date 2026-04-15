---
name: xundao-deploy
description: 寻道（xundao）项目的完整部署技能。当需要部署、发布、更新或维护该网站时触发，包括 Docker+Nginx+Node 后端架构、腾讯云轻量应用服务器环境配置、安全组端口开放、容器管理等全部流程。
---

# 寻道（xundao）项目部署技能

## 项目概述

- **项目名称**: 寻道 (Xun Dao)
- **类型**: 个人独立网站（数字修真者录）
- **技术栈**: 纯 HTML + Three.js (WebGL) 前端 + Node.js/Express 后端
- **架构**: Docker 容器化部署，Nginx 反向代理
- **仓库**: `/root/.openclaw/workspace/app-web/`

## 架构图

```
用户请求 (HTTP :80)
      ↓
  Nginx (容器内 :80)
      ↓
  反向代理 /api/* → Node.js (:3000)
  静态文件 /       → /usr/share/nginx/html/
      ↓
  Node.js 服务 (:3000)
      ↓
  本地存储 (localStorage)
```

## 核心文件

| 文件 | 说明 |
|------|------|
| `deploy/Dockerfile` | 多阶段构建：Node.js builder + Alpine 运行镜像 |
| `deploy/nginx.conf` | Nginx 配置：静态托管 + API 代理 |
| `server/server.js` | Express 后端，提供产品 API |
| `server/package.json` | 后端依赖：express, cors |
| `index.html` | 欢迎页（首页） |
| `products.html` | 产品展示页 |
| `admin.html` | 管理员后台 |

---

## 部署流程

### Step 1: 构建 Docker 镜像

```bash
cd /root/.openclaw/workspace/app-web
docker build -t xundao-backend .
```

### Step 2: 运行容器

```bash
docker run -d \
  --name xundao-backend \
  -p 80:80 \
  --restart unless-stopped \
  xundao-backend
```

### Step 3: 验证部署

```bash
# 检查容器状态
docker ps --filter "name=xundao"

# 检查主页
curl -s -o /dev/null -w "%{http_code}" http://localhost/

# 检查 API
curl -s http://localhost/api/products
```

### Step 4: 开放 80 端口（腾讯云轻量应用服务器）

1. 登录 [腾讯云控制台](https://console.cloud.tencent.com/lighthouse)
2. 进入 **实例** → 选择服务器实例
3. 点击 **防火墙** 或 **安全组** 标签
4. 添加入站规则：协议 **TCP**，端口 **80**，来源 `0.0.0.0/0`

> ⚠️ 如使用防火墙模板：创建模板后，还需点击 **"设置实例防火墙"** 将模板绑定到实例

---

## 常用维护命令

```bash
# 查看容器日志
docker logs xundao-backend --tail 50

# 重启容器
docker restart xundao-backend

# 重新部署（先删后启）
docker stop xundao-backend && docker rm xundao-backend
docker build -t xundao-backend /root/.openclaw/workspace/app-web
docker run -d --name xundao-backend -p 80:80 --restart unless-stopped xundao-backend

# 进入容器排查
docker exec -it xundao-backend sh
```

---

## 故障排查

### 502 Bad Gateway

**原因**: Nginx 无法连接到后端 Node 服务

**排查**:
```bash
# 1. 确认容器运行中
docker ps --filter "name=xundao"

# 2. 确认进程存活
docker exec xundao-backend sh -c "ps aux | grep -E 'nginx|node'"

# 3. 确认端口监听
docker exec xundao-backend sh -c "ss -tlnp | grep -E '80|3000'"

# 4. 确认 Node 日志
docker exec xundao-backend sh -c "cat /tmp/node.log"
```

**常见原因**: 云服务器安全组/防火墙未开放 80 端口（见 Step 4）

### 页面空白/静态资源 404

**排查**: 检查 Nginx 是否正确托管静态文件
```bash
docker exec xundao-backend ls /usr/share/nginx/html/
```

### API 无法访问

```bash
# 在容器内测试
docker exec xundao-backend wget -q -O - http://127.0.0.1:3000/api/products
```

---

## 项目结构

```
app-web/
├── index.html              # 欢迎页
├── products.html           # 产品展示页
├── admin.html              # 管理员后台
├── CLAUDE.md               # 项目需求文档
├── css/
│   └── style.css           # 共享样式
├── js/
│   └── app.js              # 共享脚本
├── server/
│   ├── server.js           # Express 后端
│   ├── package.json        # 后端依赖
│   └── local-dev.js       # 本地开发入口
└── deploy/
    ├── Dockerfile          # Docker 构建文件
    ├── nginx.conf          # Nginx 配置
    └── xundao.conf         # 域名配置示例
```

---

## 参考文档

- 部署配置详情: [references/deploy-config.md](references/deploy-config.md)
- Nginx 配置详解: [references/nginx-conf.md](references/nginx-conf.md)
