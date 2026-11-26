# Tinyauth for TOS

Tinyauth provides sign-in and authorization decisions for other apps behind a reverse proxy. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. In Docker Manager, open a terminal in the Tinyauth container. The initial username is `admin`. The generated password is available in `/data/.admin-password`, readable by the Tinyauth account and NAS administrators with Docker access.
2. The package binds to NAS loopback on port `19180`. Configure a reverse proxy on the NAS and set `TINYAUTH_APPURL` to the HTTPS URL reachable by your users before recreating the container. Use a DNS hostname and enable secure cookies. The sample URL `http://auth.tos.test:19180` is reserved for local testing.
3. Open the sign-in page to check the local user. Connect your reverse proxy using the upstream guide for your proxy. Restrict direct access to the protected apps to enforce the proxy's decisions.
4. Back up the Docker volume at `/data`, which holds the SQLite session database and credential configuration. Protect these backups. To set a permanent password, generate a replacement user with the upstream CLI, update `/data/users`, restart and sign in with it. Remove the initial password file after confirming the new login. Verify TOS data options before uninstalling.

The package disables the optional version analytics and Docker-label discovery. It runs under the image's unprivileged `tinyauth` account.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。NAS 管理员可通过 Docker 管理器的容器终端读取 `/data/.admin-password`，初始用户名为 `admin`。

服务绑定 NAS 的回环地址，端口为 `19180`。请在 NAS 上配置反向代理，把 `TINYAUTH_APPURL` 改为用户实际访问的 HTTPS 域名地址并重建容器。开启安全 Cookie，并为跨子域使用配置合适的 Cookie 域。示例地址 `http://auth.tos.test:19180` 用于本地测试。

卸载前请备份 `/data` 对应的 Docker 卷并核对 TOS 数据选项，其中包含会话数据库及凭据配置。安装包关闭可选的版本统计和 Docker 标签发现。

[Upstream / 上游项目](https://github.com/tinyauthapp/tinyauth) · [Reverse proxy setup / 代理接入](https://tinyauth.app/docs/getting-started/) · [License / 许可证](https://github.com/tinyauthapp/tinyauth/blob/v5.2.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
