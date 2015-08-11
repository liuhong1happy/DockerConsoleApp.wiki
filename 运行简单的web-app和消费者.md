本文讲解不含服务发现的简单web app的搭建，其中包括开发环境的搭建和相关容器的启动，gitlab OAuth的相关操作。

## 环境要求

- `ubuntu 14.04` 操作系统
- `python 2.7`
- `docker` 1.6+
- `nodejs`
- `yo` nodejs：angularjs前端框架生成工具[选装]
- `tornado` python库：web框架
- `docker-py` python库：docker api for python
- `pymongo` python库：mongodb驱动
- `stormed-amqp` python库：AMQP队列操作 
- `pycket` python库：redis session
- `grunt` 前端自动化构建工具
- `bower` js包管理工具
- `mongodb` 数据库[容器]
- `redis` 缓存服务[容器]
- `rabbitmq` 队列服务[容器]
- `gitlab` 代码托管工具[容器]

## Docker环境安装

    wget -qO- https://get.docker.com/ | sh

## Docker环境更新

   wget -N https://get.docker.com/ | sh

## python环境安装

    sudo apt-get install python-pip python-dev build-essential

## 安装项目python依赖包

    sudo pip install pycket stormed-amqp pymongo docker-py tornado

## 安装nodejs

    sudo add-apt-repository ppa:chris-lea/node.js 
    sudo apt-get update 
    sudo apt-get install nodejs
    npm config set registry "https://registry.npm.taobao.org"
    npm install -g npm@"3.0.0" && npm cache clear

## 安装yo angularjs框架生成工具

    npm install -g grunt-cli bower yo

## 克隆代码

    git clone https://github.com/liuhong1happy/DockerConsoleApp

## 运行相关容器

    - [docker-gitbook](https://github.com/Dockerlover/docker-gitbook) 
    - [docker-redis](https://github.com/Dockerlover/docker-redis) 
    - [docker-gitlab](https://github.com/Dockerlover/docker-gitlab) 
    - [docker-mongodb](https://github.com/Dockerlover/docker-mongodb)
    - [docker-rabbitmq](https://github.com/Dockerlover/docker-rabbitmq)

## GitLab OAuth

运行相关容器过后，请修改settings.py里的相应配置。关于GitLab OAuth的设置，请参考[GitLab as OAuth2 authentication service provider](http://doc.gitlab.com/ce/integration/oauth_provider.html)。
    
创建好OAuth2过后，请将相应的client_secret和client_id复制到我们的settings.py中。

## 运行web app

   python manage.py

## 运行消费者
 
   python consumer.py