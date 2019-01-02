# KAOSer 前端部署

## 开发环境

- IDEA 
- git 
- docker 

## 获取项目 

- 从github上获取项目 

  git clone https://github.com/XLab-Tongji/KAOSer.git
  
## 导入项目

1. 打开IDEA
2. File -> Open
3. 选择项目所在文件夹

## 将项目部署在Docker上

1. 进入项目文件夹所在目录
2. cd docker
3. 构建镜像 : sudo docker build -t kaoser/draw .
4. 创建容器 : docker run -d -p 8441:8441 --name kaoser-draw kaoser/draw

## 运行项目

- 从浏览器中访问 http://localhost:8441

