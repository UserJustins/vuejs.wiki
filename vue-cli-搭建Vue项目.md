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
**拉取2.X的模板**    [官方文档有介绍](https://cli.vuejs.org/zh/guide/creating-a-project.html#%E6%8B%89%E5%8F%96-2-x-%E6%A8%A1%E6%9D%BF-%E6%97%A7%E7%89%88%E6%9C%AC) 

上面安装的vue-cli是最新的版本，如果想在更新的版本上使用vue-cli2,直接使用vue-cli2的方式创建项目是不行了，我们还需要拉取一下vue-cli2的模板才行
```shell
npm install -g @vue/cli-init
```
>cli2初始化项目的命令:   vue init webpack my-project    
