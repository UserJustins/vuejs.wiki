[babel官方文档](https://webpack.docschina.org/loaders/babel-loader/#usage)

如果仔细的阅读webpack打包的文件，发现写的ES6语法并没有转成ES5，那么就意味着可能一些对ES6还不支持的浏览器没有办法很好的运行我们的代码，如果希望将ES6的语法转成ES5,那么我们就需要使用babel,而在webpack中，我们直接使用babel对应的loader就可以了。  
`
 babel-loader 、 babel-core 、 babel-preset-es2015 
`
# 一、安装对应的babel
为了兼容webpack3.6.0，我们就安装babel-loader@7
```markdown
npm install --save-dev babel-loader@7 babel-core babel-preset-es2015
```
# 二、配置webpack.config.js文件

```markdown

module: {
  rules: [
    {
      test: /\.m?js$/,
      exclude: /(node_modules|bower_components)/,
      use: {
        loader: 'babel-loader',
        options: {
          presets: ['@babel/preset-env']
        }
      }
    }
  ]
}
```
**最后重新打包，查看bundle.js发现其中的内容变成了ES5的语法**