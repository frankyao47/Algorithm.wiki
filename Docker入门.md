## 概念
* **镜像(Image)** & **容器(Container)**：类似程序与进程的关系，容器是运行起来的镜像

## 常用指令
* 搜索可用镜像： docker search _IMAGE_
* 下载镜像： docker pull _IMAGE_NAME_(e.g. ubuntu:14.04)
* 查看本地镜像： docker images
* 运行docker： docker run -it _IMAGE_NAME_ _SHELL_CMD_
* 查看运行容器： docker ps -a
* 将容器转化为镜像：docker commit -m "_COMMENT_" -a "_USER_" _IMAGE_ID_ _NEW_IMAGE_NAME_
* 删除所有docker容器： docker rm \`docker ps -aq\`

## Docker run参数
* -it： 打开终端界面交互
* -p xx:xx： docker容器端口与主机端口映射

## Docker仓库操作
* docker hub注册： [docker hub](https://hub.docker.com/)
* 登录docker hub： docker login
* 上传镜像： docker push _IMAGE_NAME_
* 下载镜像： docker pull _IMAGE_NAME_

## Dockerfile使用--更加方便的镜像创建方式
* 参考：[Dockerfile使用](http://blog.saymagic.cn/2015/06/01/learning-docker.html#pxfky)
* 指令语法
   * `FROM IMAGE_NAME`          ------镜像名称
   * `MAINTAINER USER EMAIL`    ------维护者信息
   * `RUN SHELL CMD`            ------运行shell命令
   * `COPY SRC DEST`            ------文件拷贝
   * `EXPOSE PORT`              ------开放端口
   * `CMD ["CMD", "...."]`      ------运行容器时做的事（类似开机启动）
* 创建镜像
   1. 在当前目录下创建Dockerfile文件，编写Dockerfile
   2. 在当前目录下运行 docker build -t="_NEW_IMAGE_NAME_" .

## 其他指令
* 查看docker版本：docker version

## 参考
* [Docker简明教程](http://blog.saymagic.cn/2015/06/01/learning-docker.html)