# KAOS-service后端部署

## 运行环境
- maven 
- mongoDB
- docker
- IDEA

## 导入项目

1. 从git获取项目：https://github.com/XLab-Tongji/KAOS-service.git
2. 导入到IDEA中：File-New-Project from Existing sources-Import project from external model-Maven,选择项目的pom.xml

## 项目部署在docker

1. 在项目根目录下运行 mvn clean package  -Dmaven.test.skip=true
2. 将target文件夹中的demo-0.0.1-SNAPSHOT.jar放到docker文件夹下
3. 构建镜像：在docker文件夹下运行docker build -t kaos/service .
4. 运行容器：docker run -p 8880:8880 -d --name kaos-service kaos-service