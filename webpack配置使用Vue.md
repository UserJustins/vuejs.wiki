# 一、安装Vue.js
**Vue的三种安装方式：**  
1. 使用script标签直接引用  
2、CDN引入  
3、使用npm进行安装  

```markdown
// 运行时也是需要依赖的 所有就不使用--save-dev
npm install --save vue@2.5.21
// 还需要安装用来处理 .vue 文件的loader
npm install --save-dev vue-loader@13.0.0 vue-template-compiler@2.5.21 
```
这样安装的vue就是一个模块，这也符合我们模块化开发的思想,npm默认安装Vue的runtime-only版本。   
* runtime-only:项目的代码中不可以有任何的template   
* runtime-compiler：可以对我们代码中的template进行编译

所以我们需要对Vue的版本在webpack.config.js中进行配置，让其指向(vue/dist/vue.esm.js)来使用runtime-compiler版本
```markdown
module.exports ={
    resolve:{
       alias:{
         'vue$' : 'vue/dist/vue.esm.js'
       }
    }
}
注：在js中导入vue模块时（import Vue from 'vue'）,先来此配置文件找能适配vue的alias有没有指向特定的vue版本
```
