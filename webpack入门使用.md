[参看博客](https://segmentfault.com/a/1190000006178770)  
[webpack的官网地址](https://webpack.js.org/)  
[webpack中文官网地址](https://webpack.docschina.org/)
# webpack全局安装
webpack是依赖于Node.js环境,vue-cli2依赖webpack3.6.0的版本；因为vue-cli2中相关的配置文件没有被隐藏更利用学习vue-cli；    
所以第一次打算安装一个全局的3.6.0的webpack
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
# webpack全局使用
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
# 本地项目安装webpack
上述在终端使用的webpack都是全局的；但是实际生产开发中使用最多的就是本地webpack，即每个项目都有属于自己版本的webpack，要想配置使用本地webpack指令就需要借助Node的package.json文件，package.json可以使用npm init生成；之后在package.json中配置命令脚本就可以了。  
**注：** package.json中的script会按照一定顺序寻找命令对应位置；首先会寻找本地node_modules/.bin路径中对应的命令，如果没有找到会去全局中进行寻找

## 1、npm init 生成package.json
package.json是一个标准的npm说明文件，里面蕴含了丰富的信息，包括当前项目的依赖模块，自定义的脚本任务等等。在终端中使用npm init命令可以自动创建这个package.json文件
```shell
npm init
```
输入这个命令后，终端会问你一系列诸如项目名称，项目描述，作者等信息，不过不用担心，如果你不准备在npm中发布你的模块，这些问题的答案都不重要，回车默认即可。这是npm init完生成的package.json文件内容
```json
{
  "name": "demo",
  "version": "1.0.0",
  "description": "",
  "main": "webpack.config.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```
## 2、安装属于项目自身的webpack
在项目的根目录下执行 npm install --save-dev webpack@3.6.0
```markdown
D:\store\workspace_VSCode\vue\13.webpack\03.webpack本地安装配合package.json使用>npm install --save-dev webpack@3.6.0ack@3.6.0  
```
执行成功之后项目的根目录下就会多出 node_modules 目录；这里便是node的一些依赖包。当然项目变化的还不止这一处：package.json也发生了更改
```json
{
  "name": "demo",
  "version": "1.0.0",
  "description": "",
  "main": "webpack.config.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",

  #多了这个因为安装webpack时命令选项为--save-dev，自然就是devDependencies，即开发时的依赖；
  #webpack也只是一个打包的工具，自然和生产部署运行没有什么关系
  "devDependencies": {
    "webpack": "^3.6.0"
  }
}

```
其中  "scripts": {},为执行命令映射，我们可以将webpack命令映射成build，在终端执行打包时就可以使用npm run build 完成
```json
  
  "scripts": {
    #命令脚本映射
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack"
  },
```
## 3.执行npm run build
npm run build执行时，会去项目的package.json文件的scripts属性对象中找build属性映射的值：webpack;因此npm run build命令背后其实是webpack；熟知package.json文件中的命令是按一定的顺序指定的，自然npm run build即webpack最先执行的是本地项目的webpack（也就是项目node_modules/.bin中的webpack指令）。







