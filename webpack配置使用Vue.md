[该部分代码在(04.webpack常用loaders)](https://github.com/UserJustins/vuejs/tree/master/13.webpack/04.webpack%E5%B8%B8%E7%94%A8loaders)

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
注：在js中导入vue模块时（import Vue from 'vue'）,先来此配置文件找能适配vue模块名的alias有没有指向特定的vue版本，若有指定就是指定的版本

```

# 二、如何编写代码
## 1、需要将vue模块导入到js文件中，这里就导入进了main.js  
```javaScript
//引入vue模块
import Vue from 'vue'
//引入子组件对象
import App from './vue/App.vue'

new Vue({
  // index.html中id为app的div
  el : "#app",
  //对App组件进行注册
  components:{
    App
  },
  // 在index.html页面 id=‘app’替换该标签<app/>
  template : '<app></app>',
})

// 如果对这段代码突然存在疑虑，就可以参考之前基础部分编写的怎么在Vue中创建和注册子组件
```
## 2、子组件的创建在单独的vue文件中编写  
创建App.vue文件，内容如下：

```javaScript

<template>
  <div>
    <h1> 执行命令：npm run build</h1>
    <h3>webpack是3.6.0,loader自然不能是最新的版本，使用如下版本就好</h3>
    <p>npm install css-loader@2.0.2 --save-dev</p>
    <p>npm install style-loader@0.23.1 --save-dev</p>
    <h1 class='message'>{{message}}</h1>
  </div>
</template>

<script>
  export default {
    name: "App",
    data(){
      return{
        message : "justin"
      }
    }
  }
</script>

<style scoped>
  .message{
    color : red
  }
</style>

```


