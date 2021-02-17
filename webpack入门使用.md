# webpack安装
webpack是依赖于Node.js环境,vue-cli2依赖webpack3.6.0的版本；因为vue-cli2中相关的配置文件没有被隐藏更利用学习vue-cli；    
所以第一次安装一个全局的3.6.0的webpack
```shell
//全局安装
npm install -g webpack
//安装到你的项目目录
npm install --save-dev webpack
//安装指定版本的webpack
npm install -g webpack@3.6.0
npm install --save-dev@3.6.0
```
npm安装依赖慢的问题：可以使用淘宝的镜像，使用以下命令进行设置并永久使用
```shell
npm config set registry https://registry.npm.taobao.org
```
# webpack使用
## webpack入门使用
首先需要对整体的目录结构有个粗略的认识，学习时练习的代码写在D:\store\workspace_VSCode\vue\13.webpack\01.webpack入门体验>下，项目目录结构如下：        

***
  
│&nbsp;index.html        
├─dist              
└─src       
&nbsp;&nbsp;    │  info.js    
&nbsp;&nbsp;    │  main.js    
&nbsp;&nbsp;    │  mathUtils.js    

***

info.js和mathUtils.js分别使用了CommonsJS和ES6进行导出，main.js对这两个文件的导出进行了相对应的导入；编写完成以后使用该命令对项目进行打包
```cmd
D:\store\workspace_VSCode\vue\13.webpack\01.webpack入门体验>webpack ./src/main.js ./dist/boudle.js
Hash: 8b8aada69c81ed439e5e
Version: webpack 3.6.0
Time: 115ms
    Asset     Size  Chunks             Chunk Names
boudle.js  3.54 kB       0  [emitted]  main
   [0] ./src/main.js 218 bytes {0} [built]
   [1] ./src/mathUtils.js 161 bytes {0} [built]
   [2] ./src/info.js 47 bytes {0} [built]
```
打包成功之后 dist 文件夹中就会生成boudle.js
***
  
│&nbsp;index.html        
├─dist      
|&nbsp;&nbsp; boudle.js      
└─src       
&nbsp;&nbsp;    │  info.js    
&nbsp;&nbsp;    │  main.js    
&nbsp;&nbsp;    │  mathUtils.js    

***
在index.html中引入boudle.js即可
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <!--引入打包好的boudle.js文件-->
  <script src="./dist/boudle.js"></script>
</body>
</html>
```