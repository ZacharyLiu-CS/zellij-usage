# 通过 Nginx 暴露 Zellij Web Session 的配置说明

> 状态：**已部署方案 A（独立端口 8083）**，方案 B 已撤回。配置已写入 `/etc/nginx/nginx.conf` 并 reload，端到端验证通过。

## 背景

- `zellij share` 启动的 web server 监听在 `http://localhost:8082/`，本机浏览器可访问。
- 服务器 IP：`9.135.148.20`
- 目标：通过 `http://9.135.148.20:8083/` 让外部浏览器访问到 zellij session。
- zellij-web 客户端不支持 subpath 部署，所有路径都硬编码在根 `/` 下（`/assets/*`、`/ws/*`、`/command/*`、`/session`）。

---

## 为什么独立端口方案最简单可靠

抓取 `http://localhost:8082/` 返回的 HTML 和 JS，zellij-web 一共用到的根路径有 5 类：

| 路径 | 用途 | 直连 8082 响应 |
|------|------|--------------|
| `/` | 入口页面 | 200 |
| `/assets/*` | 静态资源（CSS/JS/字体） | 200 |
| `/ws/*` | WebSocket（terminal / control） | 401（要 web_client_id） |
| `/command/login` | 认证接口 | 405（要 POST） |
| `/session` | session 查询接口 | 401（要认证） |

URL 都是 `window.location.host` + 根路径拼接，不含任何 subpath 前缀。

- **方案 B（subpath `/zellij/`）** 需要配 5 个 location，且 `/assets/`、`/ws/`、`/command/`、`/session` 这几个根路径被 zellij 独占，容易和其他服务冲突。
- **方案 A（独立端口）** 只需 1 个 server block，整条 `/` 直接代理到 `127.0.0.1:8082`，zellij-web 仍以为自己跑在根路径下，所有 URL 自然走根路径，零冲突。

---

## 已部署的配置

`/etc/nginx/nginx.conf` 在 `http {}` 块内追加了一个新的 server block（监听 8083 端口），插入位置在原 `listen 28081` server 块之后：

```nginx
# Zellij Web Session (方案 A: 独立端口 8083)
# zellij-web 客户端硬编码了根路径 (/assets/*, /ws/*, /command/*, /session)，
# 不支持 subpath 部署，因此用独立端口整条 / 直接代理到 8082，不做 path 改写。
server {
    listen       8083;
    listen       [::]:8083;
    server_name  _;

    # 可选：加 Basic Auth 防止任意人访问
    # auth_basic           "Restricted";
    # auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:8082;

        # WebSocket 升级（nginx.conf 顶部已定义 $connection_upgrade map）
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 终端实时性
        proxy_buffering off;

        # WS 长连接
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

**访问**：`http://9.135.148.20:8083/`

如果防火墙/安全组有限制，放通 8083 端口即可。

---

## 80 端口已恢复原状

80 端口 default server 中那个原始的简单 `location /zellij/` 块**保留未动**（恢复到了配置 zellij 之前的状态）。它现在实际上不工作（zellij-web 不识别 `/zellij/` 前缀），但保留它不影响 80 端口其他功能。如果需要也可以删掉，删掉后 80 端口访问 `/zellij/` 会返回 404。

---

## 应用配置的命令

```bash
# 1. 测试配置语法
sudo nginx -t

# 2. reload
sudo nginx -s reload
```

---

## 已完成的端到端验证

通过 nginx 8083 端口访问的 5 个路径，响应状态码与直连 8082 完全一致（证明 nginx 转发正确）：

| 路径 | 通过 nginx :8083 | 直连 8082 | 说明 |
|------|------------------|----------|------|
| `/` | 200 | 200 | 入口页面 |
| `/assets/style.css` | 200 | 200 | 静态资源 |
| `/ws/terminal` | 401 | 401 | zellij 本身要 web_client_id（浏览器走完 auth 流程后才能连） |
| `/command/login` | 405 | 405 | GET 不允许，需要 POST（端点存在） |
| `/session` | 401 | 401 | zellij 本身要认证 |

同时确认 80 端口已不再代理 zellij 相关路径：
- `http://9.135.148.20/assets/style.css` → 404 ✓
- `http://9.135.148.20/ws/terminal` → 404 ✓

**浏览器验证步骤**：
1. 打开 `http://9.135.148.20:8083/`
2. 页面应出现终端界面，光标可点击、键盘可输入
3. 浏览器 DevTools → Network → WS，应看到 `/ws/terminal` 连接状态为 `101 Switching Protocols`

---

## 备份

- 修改前的备份：`/etc/nginx/nginx.conf.bak.20260630-163042`（zellij 方案 B 之前的原始状态）

回滚命令（删掉新增的 8083 server block）：
```bash
sudo cp /etc/nginx/nginx.conf.bak.20260630-163042 /etc/nginx/nginx.conf
sudo nginx -t && sudo nginx -s reload
```

---

## 故障排查

| 现象 | 原因 | 解决 |
|------|------|------|
| 浏览器打不开 8083 端口 | 防火墙/安全组未放通 | 放通 8083 端口 |
| 页面打开 404 | 后端 zellij 没启动 | `curl http://localhost:8082/` 确认 zellij 在跑 |
| 页面加载完整但终端黑屏无输出 | WebSocket 没连上 | 检查 `location /` 是否带 `Upgrade` / `Connection` 头 |
| WS 连接 1 分钟后断开 | `proxy_read_timeout` 默认 60s | 设为 `3600s` |
| 终端输出有延迟/卡顿 | `proxy_buffering` 开启 | 设为 `off` |
| `nginx -t` 报 `permission denied` | 非 root 用户 | 加 `sudo` |

---

## 现有配置位置参考

- nginx 主配置：`/etc/nginx/nginx.conf`
  - 顶部 `http {}` 块里已经定义了 `$connection_upgrade` map，可以直接用
  - 方案 A 的 8083 server block 在原 `listen 28081` server 块之后
- upstream 配置目录：`/etc/nginx/conf.d/`（包含 `tiup-visualizer-upstream.conf`）
- 默认 server include 目录：`/etc/nginx/default.d/`（包含 `tiup-visualizer.conf`）
