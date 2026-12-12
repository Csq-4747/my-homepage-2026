# 个人主页 Docker 部署作业

## 项目说明
本项目使用纯 HTML 编写了一个个人简介页，通过编写 Dockerfile 构建为 nginx 镜像，并使用 Docker Compose 配置了 web（网页服务）和 proxy（反向代理）两个容器。

## 运行方式

### 1. 单容器运行（任务三）
```bash
docker build -t my-homepage .
docker run -d -p 12312:80 my-homepage
```
![网页截图](screenshot.png)

---

## 作业问题回答

### 任务三：Dockerfile 与单容器
1. **Dockerfile 里需要哪些指令？**
   - `FROM nginx:1.27-alpine`：指定基础镜像。
   - `COPY index.html /usr/share/nginx/html/index.html`：将本地 HTML 文件复制到容器内的 nginx 默认站点目录。
   - `EXPOSE 80`：声明容器内部服务监听的端口（仅作文档说明）。
2. **为什么选 nginx？页面放哪个目录？**
   nginx 轻量、性能好，适合纯静态页面。默认放网页的目录是 `/usr/share/nginx/html`。
3. **EXPOSE 和端口映射的区别？**
   `EXPOSE` 只是镜像内声明的“文档”说明，并不会将端口暴露到宿主机；`-p 12312:80` 才是真正的运行时端口映射，外部才能真正访问。
4. **修改页面后为什么要重新构建？**
   因为 `COPY` 命令是在构建镜像时把文件写死进镜像层的。修改本地文件不会影响已有镜像，必须重新 `docker build` 才能生效。
5. **ENV 是什么？**
   用于设置容器内的环境变量。例如设置时区 `ENV TZ=Asia/Shanghai`，或者在运行配置数据库地址时使用。

### 任务四：镜像仓库、命名空间与版本
- 选用了 `docker.io/library/nginx:1.27-alpine`。
- **`1.27-alpine` vs `latest`**：`1.27-alpine` 是固定版本，内容确定、可复现；`latest` 是浮动标签，内容会随官方更新变化，不稳定。
- **后缀**：`alpine` 代表基于 Alpine Linux 的极简版，体积最小；`slim` 代表基于 Debian 的精简版；`bookworm` 代表基于 Debian 12 的完整版。
- **命名空间**：`library` 是官方维护的镜像，安全可靠；`bitnami` 是第三方维护的镜像，通常做了特定的安全或配置优化，不能混用。

### 任务五：Compose 两容器与网络
1. **docker-compose 是什么？**
   定义和运行多容器应用的工具。一条命令即可起多个容器，并自动配置网络，便于复现。
2. **哪个服务需要发布端口？**
   只有 `proxy` 服务需要发布端口（`ports: "12312:80"`），`web` 不需要对外发布。
3. **proxy 如何用服务名访问 web？为什么 web 不需要发布端口？**
   Compose 会自动创建内部网络并提供内置 DNS，proxy 通过 `proxy_pass http://web:80;` 即可找到 web。web 不需要发布端口，因为同一网络内的容器可以通过内部端口直接通信。
4. **默认在什么网络里？服务名怎么解析？**
   默认在 Compose 创建的 bridge 网络里。Docker 内置 DNS 会自动把服务名（如 web）解析为对应容器的 IP。
5. **depends_on 能保证 web 准备好吗？**
   不能。它只保证启动顺序，不保证内部服务（如 nginx）已就绪。严格场景需配合 healthcheck 使用。