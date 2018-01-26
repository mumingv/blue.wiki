## 搭建初始环境（2018-01-24）

### 安装步骤

#### 安装vue-cli脚手架工具

```
$ npm install --global vue-cli
```


#### 使用vue-cli脚手架工具创建基于webpack的项目目录
```
$ vue init webpack blue

? Project name blue
? Project description A Vue.js project
? Author mumingv <mumingv@163.com>
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? No
? Set up unit tests No
? Setup e2e tests with Nightwatch? No
? Should we run `npm install` for you after the project has been created? (recom
mended) npm

   vue-cli · Generated "blue".


# Installing project dependencies ...
# ========================


> fsevents@1.1.3 install /Users/muming/temp/blue/node_modules/fsevents
> node install

[fsevents] Success: "/Users/muming/temp/blue/node_modules/fsevents/lib/binding/Release/node-v57-darwin-x64/fse.node" already installed
Pass --update-binary to reinstall or --build-from-source to recompile

> uglifyjs-webpack-plugin@0.4.6 postinstall /Users/muming/temp/blue/node_modules/webpack/node_modules/uglifyjs-webpack-plugin
> node lib/post_install.js

npm notice created a lockfile as package-lock.json. You should commit this file.
added 1258 packages in 29.73s

# Project initialization finished!
# ========================

To get started:

  cd blue
  npm run dev

Documentation can be found at https://vuejs-templates.github.io/webpack
```

#### 启动项目

项目启动后，浏览器输入：[http://localhost:8080](http://localhost:8080)，就可以查看项目效果了。

```
$ cd blue/
$ npm run dev

> blue@1.0.0 dev /Users/muming/temp/blue
> webpack-dev-server --inline --progress --config build/webpack.dev.conf.js

 95% emitting                                                                 b
 DONE  Compiled successfully in 2562ms                                  09:08:04

 I  Your application is running here: http://localhost:8080
```

### 参考资料

* [官方指导](https://cn.vuejs.org/v2/guide/installation.html#命令行工具-CLI)

