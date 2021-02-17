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
## webpack初体验
首先需要对整体的目录结构有个粗略的认识，学习时练习的代码写在D:\store\workspace_VSCode\vue\13.webpack\01.webpack入门体验>下，项目目录结构如下：        

***
  
│　index.html        
├─dist              
└─src       
　│　info.js    
　│　main.js    
　│　mathUtils.js    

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
  
│　index.html        
├─dist      
|　　boudle.js      
└─src       
　│　info.js    
　│　main.js    
　│　mathUtils.js    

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
## webpack的入门配置使用
**怎样将“webpack ./src/main.js ./dist/boudle.js”命令简化成 “webpack”命令**？上面使用了webpack ./src/main.js ./dist/boudle.js命令进行main.js文件的打包，其中需要指定源文件和目标文件，其实这个两个路径是可以配置在指定的配置文件中；配置完成之后就可以简单的使用webpack命令完成打包的动作.这个配置文件有个**特定的名字**就叫webpack.config.js；并且和src是同级。
### 1、项目的目录结构
D:\store\workspace_VSCode\vue\13.webpack\02.webpack入门配置>tree /F
***
│ index.html     
│ webpack.config.js     
│     
├─dist     
│  bundle.js     
│     
└─src     
 │ info.js     
 │ main.js      
 │ mathUtils.js      
***
### 2、webpack.config.js
**注：**“__dirname”是node.js中的一个全局变量，它指向当前执行脚本所在的目录    
```javaScript
module.exports = {
  entry: __dirname + "/src/main.js", 
  output: {
      path: __dirname + "/dist",
      filename: "bundle.js"
  },
}
```
### 3、index.js
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script src="./dist/boudle.js"></script>
</body>
</html>
```
### 4、执行webpack命令进行打包
```markdown
D:\store\workspace_VSCode\vue\13.webpack\02.webpack入门配置>webpack
Hash: cba06ee704dec38d5de6
Version: webpack 3.6.0
Time: 49ms
    Asset     Size  Chunks             Chunk Names
bundle.js  3.54 kB       0  [emitted]  main
   [0] ./src/main.js 218 bytes {0} [built]
   [1] ./src/mathUtils.js 161 bytes {0} [built]
   [2] ./src/info.js 47 bytes {0} [built]
```








