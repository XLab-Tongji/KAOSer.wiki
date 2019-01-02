# Kaos-management 管理端部署

## 环境需求

- nodejs
- npm
- docker
- idea

## 导入项目
1. 从github上导入项目 git clone https://github.com/XLab-Tongji/KAOS-manager.git
2. 打开idea， File - open, 打开项目文件夹
3. 安装依赖：在项目根目录下打开控制台，输入npm install
4. 运行项目： npm run dev

## 项目部署在docker
1. 打包成镜像：sudo docker build -t kaos-management .
2. 运行： docker run -d -p 8091:8091 --name kaos/management kaos-management
3. 在浏览器中输入https://localhost:8091/views/home/list.html访问项目