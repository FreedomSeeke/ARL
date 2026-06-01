1. 更新系统 & 安装 Docker

```
apt update -y

apt install docker.io -y

systemctl enable docker

systemctl start docker
```

2. 安装 Docker Compose

`apt install docker-compose -y`

验证：

`docker-compose version`

3. 配置 Docker 镜像加速（关键）

```
mkdir -p /etc/docker

nano /etc/docker/daemon.json
```

写入以下内容：

```json
{
  "registry-mirrors": [
    "https://2a6bf1988cb6428c877f723ec7530dbc.mirror.swr.myhuaweicloud.com",
    "https://docker.m.daocloud.io",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com",
    "https://dockerhub.icu",
    "https://docker.registry.cyou",
    "https://docker-cf.registry.cyou",
    "https://dockercf.jsdelivr.fyi",
    "https://docker.jsdelivr.fyi",
    "https://dockertest.jsdelivr.fyi",
    "https://mirror.aliyuncs.com",
    "https://dockerproxy.com",
    "https://docker.nju.edu.cn",
    "https://docker.mirrors.sjtug.sjtu.edu.cn",
    "https://docker.mirrors.ustc.edu.cn",
    "https://mirror.iscas.ac.cn",
    "https://docker.rainbond.cc"
  ]
}
```

重启 Docker：

```
systemctl daemon-reexec

systemctl restart docker
```

4. 克隆 ARL 项目

```
git clone https://github.com/honmashironeko/ARL-docker.git

cd ARL-docker
```

5. 修复脚本换行问题（必须）

```
apt install dos2unix -y

find . -name "*.sh" -exec dos2unix {} \;
```

6. 启动 ARL（标准方式）

`docker-compose up -d`

7. 检查运行状态

`docker ps`

正常应该看到：

```
arl_web
arl_worker
arl_scheduler
arl_mongodb
arl_rabbitmq
```

8. 访问 ARL

浏览器打开：

`https://你的服务器IP:5003`

账号：admin          密码：honmashironeko

<img width="1919" height="1079" alt="屏幕截图 2026-06-02 002037" src="https://github.com/user-attachments/assets/4f847f8b-f914-4dce-8b99-df7293afc4ec" />

<img width="1919" height="1079" alt="屏幕截图 2026-06-02 001942" src="https://github.com/user-attachments/assets/1bba5d2f-369b-4463-8697-08d718549d7d" />

<img width="1919" height="1079" alt="屏幕截图 2026-06-02 001946" src="https://github.com/user-attachments/assets/a105bc4e-ed86-45df-bbcc-2d6cb546614c" />

<img width="1919" height="1079" alt="屏幕截图 2026-06-02 001950" src="https://github.com/user-attachments/assets/1db8ff15-160d-437f-98df-55c2c45a97ba" />

<img width="1919" height="1079" alt="屏幕截图 2026-06-02 001955" src="https://github.com/user-attachments/assets/655233e3-2f5d-4d70-b8c5-aa9d0fe920dd" />


## 致谢

本项目部分安装与部署流程参考以下开源项目：

[ARL Docker](https://github.com/honmashironeko/ARL-docker)
