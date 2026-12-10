# 个人主页 Docker 部署作业

## 项目说明
本项目使用纯 HTML 编写了一个个人简介页，通过编写 Dockerfile 构建为 nginx 镜像，并使用 Docker Compose 配置了 web（网页服务）和 proxy（反向代理）两个容器。

## 运行方式

### 1. 单容器运行（任务三）
```bash
docker build -t my-homepage .
docker run -d -p 12312:80 my-homepage
![网页截图](screenshot.png)
（单容器和双容器均测试成功）
好玩好玩好玩
（作业已完成）
