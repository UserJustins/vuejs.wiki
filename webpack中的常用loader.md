[loaders官方文档](https://webpack.docschina.org/loaders/)  
loader 用于对模块的源代码进行转换。loader 可以使你在 import 或 "load(加载)" 模块时预处理文件。因此，loader 类似于其他构建工具中“任务(task)”，并提供了处理前端构建步骤的得力方式。loader 可以将文件从不同的语言（如 TypeScript）转换为 JavaScript 或将内联图像转换为 data URL。loader 甚至允许你直接在 JavaScript 模块中 import CSS文件！  
例如，你可以使用 loader 告诉 webpack 加载 CSS 文件，或者将 TypeScript 转为 JavaScript。为此，首先安装相对应的 loader;接着在webpack.config.js中的modules关键字下进行配置。  
大部分的loader都可以在webpack的官网中找到，并且学习对应的用法。  
# webpack处理[css](https://webpack.docschina.org/loaders/css-loader/)资源文件
首先，需要先安装 css-loader：**注意版本**
```shell
#当然安装最新的版本可能会不兼容
npm install --save-dev css-loader
npm install --save-dev style-loader
#webpack3.6.0就使用下面的版本就好
  npm install css-loader@2.0.2 --save-dev
  npm install style-loader@0.23.1 --save-dev
```
接着在webpack.config.js中进行配置，当然这些都需要将对应的css文件已经引入到了main.js文件中（require（css文件路径），不需要变量接收）
```markdown
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};
```
# webpack处理图片资源文件

***

在日常开发中，我们可能会在下面三种情况使用图片：  
1.HTML 中通过img标签等方式引入；
```html
<img src="./imges/img.jpg">
```  
2.CSS 中通过src等方式引入；  
```css
background-image:url(./images/img.jpg)
```
3.JavaScript 中使用图片的 URL；  

***

怎么使用图片我们了解了，但是怎么让 Webpack 识别图片，并且能够打包输出呢？这时候就需要借助 loader 了，这里有两个 loader 可以使用：  
* file-loader:能够根据配置项复制使用到的资源（不局限于图片）到构建之后的文件夹，并且能够更改对应的链接；
* url-loader:包含 file-loader 的全部功能，并且能够根据配置将符合配置的文件转换成 Base64 方式引入，将小体积的图片 Base64 引入项目可以减少 http 请求，也是一个前端常用的优化方式。

***
## 一、url-loader处理css中图片资源
### 1、css文件中使用图片作为背景  
文件的大小是需要进行关注的，因为module中配置的limit的大小是图片使用url-loader进行处理的前提  
```css
body{
  background: url(../img/720.jpg);
}
```
### 2、在js文件中导入css文件  
本次就在main.js中直接导入
```javaScript
//引用css文件
require('./css/normal.css')
```
### 3、安装url-loader@1.1.2(兼容webpack@3.6.0)
```markdown
npm install --save-dev url-loader@1.1.2
```
### 4、webpack.config.js中配置module
```markdown
  module: {
      {
        test: /\.(png|jpg|gif)$/i,
        use: [
          {
            loader: 'url-loader',
            options: {
              // 小于limit指定大小的图片，就使用url-loader，否则就要使用file-loader
              //如果大于或等于limit指定大小，则按照相应的文件名和路径打包图片；如果小于，则将图片转成base64格式的字符串。
              limit: 30000,
              name:'images/[name]-[hash:8].[ext]',
              //images:图片打包的文件夹；
              //[name]和[ext]：设定图片按照本来的文件名和扩展名打包，不用进行额外编码
              //[hash:8]：获取hash值的前八位作为图片名，可以避免重名。
            },
          },
        ],
      },
    ],
  },
```
### 5、npm run build打包项目
需要记住npm run build命令执行的时候首先是去到webpack.json找script对象的build属性所映射的指令。  

***

## 二、file-load处理css中的图片资源
**保证此时的图片大小是远远大于3000kb，webpack.config.js文件内容如下**
```markdown
module.exports = {
  entry: __dirname + "/src/main.js", 
  output: {
      path: __dirname + "/dist",
      filename: "bundle.js"
  },
  module: {
    rules: [
      // 处理css的loader
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
      // 处理将图片资源转成 data url 进行处理
      {
        test: /\.(png|jpg|gif)$/i,
        use: [
          {
            loader: 'url-loader',
            options: {
              // 小于limit指定大小的图片，就使用url-loader，否则就要使用file-loader
              //如果大于或等于limit指定大小，则按照相应的文件名和路径打包图片；如果小于，则将图片转成base64格式的字符串。
              limit: 3000,
              name:'images/[name]-[hash:8].[ext]',
              //images:图片打包的文件夹；
              //[name]和[ext]：设定图片按照本来的文件名和扩展名打包，不用进行额外编码
              //[hash:8]：获取hash值的前八位作为图片名，可以避免重名。
            },
          },
        ],
      },
    ],
  },
}
```
**css中的图片资源大于url-loader中limit指定的字节数，再次使用npm run build指令会报如下的错误:Cannot find module 'file-loader'**
```java
ERROR in ./src/img/720.jpg
Module build failed: Error: Cannot find module 'file-loader'
```
### 1、安装file-loader@3.0.1
```markdown
npm install --save-dev file-loader@3.0.1
```
### 2、执行npm run build 
打包后的dist文件夹的目录  

│ bundle.js    
└─images  
　　　　720-3bf86500.jpg  


可以看到图片已经按照 name:'images/[name]-[hash:8].[ext]' 的规则进行了打包；但是浏览器中并没有进行背景显示  
`Firefox 无法在 /D:/store/workspace_VSCode/vue/13.webpack/04.webpack常用loaders/images/720-3bf86500.jpg 找到该文件。仔细查看路径就不难发现少了一级/dist,正确的路径应该是D:/store/workspace_VSCode/vue/13.webpack/04.webpack常用loaders/dist/images/720-3bf86500.jpg;问题的根本原因就是此时因为技术能力有限并没有将index.html也打包到dist文件中（实际上是要的）；目前暂时的解决办法就是使用publicPath拼接上dist`  
在webpack.config.js文件中临时添加publicPath进行解决
```markdown
module.exports = {
  entry: __dirname + "/src/main.js", 
  output: {
      path: __dirname + "/dist",
      filename: "bundle.js",
      publicPath : "dist/"
  },
}
```
