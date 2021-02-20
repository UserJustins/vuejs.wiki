[官方文档](https://cli.vuejs.org/zh/guide/installation.html)

>关于旧版本  
Vue CLI 的包名称由 vue-cli 改成了 @vue/cli。 如果你已经全局安装了旧版本的 vue-cli (1.x 或 2.x)，  
你需要先通过 npm uninstall vue-cli -g 或 yarn global remove vue-cli 卸载它。

**环境依赖**:  vue-cli依赖Node.js和全局的webpack  

# 一、安装vue-cli
```shell
npm install -g @vue/cli
```
vue-cli的版本也是向下兼容的，所有在此基础上也是可以使用vue-cli2的，只需要在拉取相应的模板即可。

# 二、vue-cli2
## 1、拉取2.X的模板    
[官方文档有介绍](https://cli.vuejs.org/zh/guide/creating-a-project.html#%E6%8B%89%E5%8F%96-2-x-%E6%A8%A1%E6%9D%BF-%E6%97%A7%E7%89%88%E6%9C%AC) 

上面安装的vue-cli是最新的版本，如果想在更新的版本上使用vue-cli2,直接使用vue-cli2的方式创建项目是不行了，我们还需要拉取一下vue-cli2的模板才行
```shell
npm install -g @vue/cli-init
```
## 2、初始化创建vue-cli2项目
>cli2初始化项目的命令:   vue init webpack my-project   

## 3、vue-cli2项目结构部分目录说明

build目录和config目录都是webpack的相关配置，先从package.json的script命令开始不难理解build目录下的文件作用。  
```json

  "scripts": {
    "dev": "webpack-dev-server --inline --progress --config build/webpack.dev.conf.js",
    "start": "npm run dev",
    "build": "node build/build.js"
  },

```
config目录下都是一些变量，该目录下定义的这些变量多用于build目录中的那些配置文件中。

## 4、运行服务启动项目

```
# Project initialization finished!
# ========================

To get started:

  cd cli2test
  npm run dev
```



# 三、vue-cli3
**vue-cli2和vue-cli3之间还是有较为明显的区别**   
* vue-cli3是基于webpack4打造，vue-cli2还是webpack3  
* vue-cli3是的设计原则是“零配置”，移除了根目录下的build和config等配置文件,隐藏到了其他的目录下    
* vue-cli3提供了vue ui 命令，也就是可视化配置，更加的人性化  
* 移除了static文件夹，新增了public文件夹，并且index.html移动到了public中  

## 1、vue-cli3构建初始化项目

```shell
vue create projectName
```
## 2、启动服务命令

```
 $ cd cli3test // 进到项目的根路径下
 $ npm run serve
```
## 3、vue-cli3配置文件

vue-cli3的设计原则就是零配置，相对于2的build和config的配置文件都被隐藏起来了，那么它们去了哪里？vue-cli3中将它放到了：  node_modules\@vue\cli-service\bin\vue-cli-service.js文件中；    
如果我们需要额外的自定义一些配置时，就需要在根目录下创建固定名字为vue.config.js的文件
```javaScript

module.exports = {

// 自定义项目额外的配置

}

```












 




 


 
