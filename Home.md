 
[webpack入门学习可以参看博客](https://segmentfault.com/a/1190000006178770)  
[webpack的官网地址](https://webpack.js.org/)  
[webpack中文官网地址](https://webpack.docschina.org/)  
[vue-router API](https://router.vuejs.org/zh/api/)  

# npm镜像加速
npm安装依赖慢的问题：可以使用淘宝的镜像，使用以下命令进行设置并永久使用
```shell
npm config set registry https://registry.npm.taobao.org

```

# vue-cli初始化项目
* vue-cli2: vue init webpack my-projectName 
* 大于vue-cli2的版本：vue create my-projectName

# Vue-Router懒加载

```javaScript 
{ path: '/about', component: () => import('../components/About.vue') },
{ path: '/user/:name', component: () => import('../components/User.vue') }
```





