# Cinny · Matrix 聊天客户端

[English](README.md) · 简体中文

本仓库为 [Cinny 上游](https://github.com/cinnyapp/cinny) 的镜像/分支。Cinny 是简洁的 Matrix 网页客户端，而不是 Matrix homeserver。通过 Matrix 账户进入房间、私聊和空间。原英文说明保留上游截图、徽章、入口、PGP 公钥与署名；没有独立安全审计或本组织托管声明。

![上游界面预览](https://raw.githubusercontent.com/cinnyapp/cinny-site/main/assets/preview2-light.png)

## 初次对话

1. 使用自己获授权的 Matrix homeserver（例如占位 `matrix.example.com`），选择服务器。
2. 登录或按服务器规则注册测试账户；创建/加入自己获授权的测试房间。
3. 与另一个测试用户交换无敏感数据的消息。若登录或历史同步失败，优先排查 homeserver、账号权限与联邦/加密设置，不要把凭证输给不可信的服务器。
4. 客户端不是 homeserver、账户迁移或聊天备份工具。

上游体验：[app.cinny.in](https://app.cinny.in/)，开发预览 [dev.cinny.in](https://dev.cinny.in) 可能不稳定；[桌面客户端](https://github.com/cinnyapp/cinny-desktop)。

## 本地开发

建议 Node.js 20（上游推荐），使用对应的包管理器锁文件。

```bash
git clone -b dev https://github.com/NornsInteractive/cinny.git
cd cinny
npm ci
npm start
npm run build
```

打开 Vite 打印的本地网址。构建输出 `dist/`。自托管仅需完整静态产物，可下载上游 [Release](https://github.com/cinnyapp/cinny/releases/latest) 或使用 [DockerHub](https://hub.docker.com/r/ajbura/cinny)/[GHCR](https://github.com/cinnyapp/cinny/pkgs/container/cinny)。本地容器：

```bash
docker build -t cinny:latest .
docker run --rm -p 127.0.0.1:8080:80 cinny:latest
```

访问 http://localhost:8080/。上游英文 README 中有用于校验发行包的 PGP 公钥。

## 配置和排错

- [config.json](config.json)：默认/可自定义 homeserver、推荐空间和 hashRouter。
- SPA 深链接 404：配置重写至入口（[Netlify](netlify.toml)、[Nginx](contrib/nginx/cinny.domain.tld.conf)、[Caddy](contrib/caddy/caddyfile)）；无法配置时开启 hash routing。发布子路径需修改 [build.config.ts](build.config.ts) base 并重建。
- 账户无法访问：核对服务地址与服务器策略。客户端托管不创建 Matrix homeserver、不导入旧消息。
- 没有新执行编译、部署或第三方服务连接；保持既有 Matrix 数据不变。

[路线图](https://github.com/orgs/cinnyapp/projects/1) · [贡献](CONTRIBUTING.md) · [AGPL-3.0 许可证](LICENSE)。源码位于 [src/](src/)，构建配置及命令见 [package.json](package.json)。
