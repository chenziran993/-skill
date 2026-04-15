# 部署配置详解

## Dockerfile 多阶段构建

```dockerfile
# ============ 第一阶段：构建后端 ============
FROM node:18-alpine AS builder
RUN mkdir -p /data
WORKDIR /app
COPY server/package.json ./
RUN npm install --production --registry=https://registry.npmmirror.com

# ============ 第二阶段：运行 ============
FROM node:18-alpine
# 使用阿里云 Alpine 镜像源（国内加速）
RUN sed -i 's/dl-cdn.alpinelinux.org/mirrors.aliyun.com/g' /etc/apk/repositories
RUN apk add --no-cache nginx

RUN mkdir -p /data
COPY --from=builder /app /app
COPY server/server.js /app/

# 复制网站静态文件
COPY index.html products.html admin.html /usr/share/nginx/html/
COPY css /usr/share/nginx/html/css
COPY js /usr/share/nginx/html/js

# 复制 Nginx 配置
COPY deploy/nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

RUN printf '#!/bin/sh\n\
node /app/server.js > /tmp/node.log 2>&1 &\n\
sleep 2\n\
nginx -g "daemon off;"' > /start.sh && chmod +x /start.sh

CMD ["/start.sh"]
```

## 关键设计点

### 1. 阿里云镜像源
国内服务器使用阿里云镜像加速 npm install 和 apk add：
```dockerfile
RUN sed -i 's/dl-cdn.alpinelinux.org/mirrors.aliyun.com/g' /etc/apk/repositories
```

### 2. Node.js 监听地址
server.js 必须监听 `0.0.0.0` 而非 `127.0.0.1`，否则容器内 Nginx 无法访问：
```javascript
// server.js
app.listen(3000, '0.0.0.0', () => {
  console.log('Server running on port 3000');
});
```

### 3. 启动顺序
先启动 Node.js 后台服务，再启动 Nginx：
```bash
node /app/server.js > /tmp/node.log 2>&1 &
sleep 2
nginx -g "daemon off;"
```

### 4. Nginx 配置映射
- 静态文件：`/usr/share/nginx/html/`
- API 代理：`http://127.0.0.1:3000/`
