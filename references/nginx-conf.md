# Nginx 配置详解

## 完整配置 (deploy/nginx.conf)

```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name localhost;

        # 网站根目录
        root /usr/share/nginx/html;
        index index.html;

        # API 转发到后端 Node.js
        location /api/ {
            proxy_pass http://127.0.0.1:3000/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }

        # SPA 路由支持：所有页面回退到 index.html
        location / {
            try_files $uri $uri/ /index.html;
        }

        # 静态资源缓存
        location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg)$ {
            expires 30d;
        }
    }
}
```

## 配置说明

### worker_connections
最大并发连接数，1024 足够个人网站使用。

### location /api/
将所有 `/api/*` 请求转发到 Node.js 后端：
- `proxy_pass http://127.0.0.1:3000/;` — 末尾的 `/` 会替换掉 location 前缀
- 例如：`/api/products` → `http://127.0.0.1:3000/products`

### proxy_set_header Upgrade $http_upgrade
支持 WebSocket 升级（如有需要）。

### try_files $uri $uri/ /index.html
支持 SPA（单页应用）路由：
- 先查找文件 `/$uri`
- 再查找目录 `/$uri/`
- 都找不到则回退到 `/index.html`

### expires 30d
静态资源缓存 30 天，减少重复请求。

## 域名配置示例 (deploy/xundao.conf)

如需绑定域名：
```nginx
server {
    listen 80;
    server_name 你的域名或IP;

    root /usr/share/nginx/html/xundao;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    gzip on;
    gzip_types text/plain text/css application/javascript image/svg+xml;
    gzip_min_length 1000;

    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```
