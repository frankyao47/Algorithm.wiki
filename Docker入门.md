## 概念
* **镜像** **容器**：类似程序与进程的关系，容器是运行起来的镜像

## 
* 查看docker版本：docker version
* 搜索可用镜像： docker search IMAGE
* 下载镜像： docker pull IMAGE_NAME(e.g. ubuntu:14.04)
* 查看本地镜像： docker images
* 运行docker： docker run -it IMAGE_NAME(-it打开终端供交互)
* 查看运行容器： docker ps -a