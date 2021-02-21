[官方文档](https://router.vuejs.org/zh/guide/#html)   
[vue-router API](https://router.vuejs.org/zh/api/) 

# 一、安装vue-router
```shell

npm install vue-router --save

```
一般情况下，使用vue-cli在构建项目时就会直接安装vue-router,无需再使用上述命令进行单独安装   
# 二、vue-router的使用步骤
* 导入vue-router,并使用Vue.use(VueRouter)调用
* 创建路由实例；new VueRouter({})  
* 导出路由实例，并在Vue对象中加载和使用  

# 三、vue-router的简单配置使用

* 约定俗成vue-router相关的配置文件就在src/router/index.js；  
* main.js中是Vue实例，App.vue就是Vue实例的模板；  

## 1、配置vue-router
上面提到vue-router的相关的配置就在src/router/index.js；  
* 1、vue-router就是一个插件，插件在Vue中使用的第一步就是Vue.use(插件名)的方式来注册；  
* 2、Vue.use(VueRouter):可以看到首先需要导入Vue和VueRouter两模块到index.js文件中；   
* 3、创建VueRouter对象，编写路由规则并导出；  
 **router/index.js**
```javaScript
// 1、导入vue和vue-router两模块,和要路由的组件
import Vue from 'vue'
import VueRouter from 'vue-router'
import Home from '../components/Home.vue'

// 2、Vue.use(VueRouter)
Vue.use(VueRouter)

const routers  = [
  { path : '/', redirect:'/home'},
  { path : '/home', component : Home}
]

// 3、创建 VueRouter 实例并导出
export default new VueRouter({
  routes : routers,
  // 使用history对象的来改变路径，这样路径中就不会出现#
  mode : 'history',
  // 给当前活跃的路由的class对象起个别名（默认为 router-link-active和router-link-exact-active）
  linkActiveClass : 'active',
  linkExactActiveClass : 'exact-active'
})

```
* 4、path和component是一一映射的关系，因此还需要组件（Home.vue文件）
**组件**
```javaScript
<template>
    <div class="home">
       <h1>{{message}}</h1>
    </div>
</template>
<script>
    export default {
        name : 'Home',
        data(){
            return{
                message : 'This is Home page'
            }
        }
    };
</script>
<style>
    .home{
        color: blue;
    }
</style>

```
* 5、当path和已经创建好的component对象映射后;还需VueRouter对象挂载给Vue实例的router属性；    
**main.js**
```javaScript
import Vue from 'vue'
import App from './App.vue'
// ./router:默认为 ./router/index.js
import router from './router'


Vue.config.productionTip = false

new Vue({
  // 名字真的不敢胡来
  router,
  render: h => h(App)
}).$mount('#app')

```
* 6、router-link和router-view分别绑定path给页面元素和指定component的渲染位置；  
```javaScript
<template>
    <div id="app">
      <router-link to="/home">首页</router-link>
      <div class="show">
        <router-view></router-view>
      </div>
    </div>
</template>
<script>
    export default {
      name : "App"
    };
</script>
<style>

  .show{
    width: 300px;
    height: 300px;
    background: burlywood;
  }
</style>

```

# 四、router-link的常用属性

* to:指定跳转的path  
* tag:指定将router-link标签进行替换渲染  
* replace:页面在路由的时候默认使用history.pushState('/home')跳转；它可以禁止使用向前向后来跳转页面   
```html
<router-link to="/home" tag="button" replace>首页</router-link>

```

# 五、动态路由
动态路由让我想起了rustful风格的请求路径；比如查询id为1的员工详情，restful风格的url【http://localhost:8080/webapplication/user/1】;同理vue中的动态路由想要解决的问题让我觉得和rustful风格的get请求方式很像    
像Vue-router中 /user/foo 和 /user/bar 都将映射到相同的路由/user。其中/foo和/bar就是路径参数；“路径参数”使用冒号 : 标记

>{ path : '/user/:param', component : User},  

当匹配到一个路由时，参数值会被设置到 `this.$route.params`

**例子**：   
1、路由出去
```
<router-link to="/user/张三"  replace  tag="button">用户详情</router-link>
```
2、路由参数使用【:】动态绑定
```
{ path : '/user/:name', component : User},
```
3、获取路由参数的值

```
<p>姓名:{{$route.params.name}}</p>
```

















