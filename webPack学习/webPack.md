# webPack

## 一、webPack简介

案例问题分析，一个html文件中，引入一个`less`样式文件，以及js中使用ES6中的`import模块`语法。

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>webPack简介</title>
    <!-- 直接在html文件在引入less文件样式 浏览器中不会生效，因为浏览器只认识css样式 -->
    <link rel="stylesheet" href="./index.less" />
  </head>
  <body>
    <h1 id="title">hello webPack</h1>
    <!-- 引入js文件 -->
    <script src="./index.js"></script>
  </body>
</html>
```

less文件内容

```less
body,html{
    margin: 0;
    padding: 0;
    height: 100%;
    background-color: pink;
    #title{
        color:red
    }
}
```

js文件内容

```js
import $ from "jquery"; //js中使用import引入第三方模块

$("#title").click(() => {
  $("body").css("backgroundColor", "deepink");
});
```

启动html文件，**会发现less文件的样式没有效果，js文件也会报错**。因为浏览器并**不能识别less文件样式，也不支持import模块**。

为解决上边问题，就需要通过一种工具`less-loader`，将less文件转化为css文件。还需要通过另一种工具`eslint`，帮我们将js文件中ES6高级语法转化为低版本浏览器能识别的ES5语法。或许之后还需要**其他工具**将浏览器不认识的内容编译成能识别的内容。

如果上边每一个小工具都程序员自己维护就很麻烦，这时前端就提出一个概念**构建工具**。

所谓**构建工具**就是通过一个**大工具去管理这些小工具**。这样程序员只需要通过**大工具的配置**就可以统一管理所有小工具。

### 1.1 webPack是什么

webPack是一种前端资源**构建工具**，也是一个**静态模块打包器**(module bundler)。

webPack打包流程：

1. webPack先会去找到项目的入口文件`main.js`(也就是项目最开始执行的文件)，以它为起点开始编译；
2. 然后会将入口文件中**引入的资源**也就是依赖，记录好形成一个**依赖关系树状图**，例如入口文件`main.js`引入了一个js文件，这个js文件中又引入一个jquery包，这样就会形成一个三层依赖；
3. 形成好依赖关系树状图后，webPack就会根据该图**依次引入相关依赖**形成一个代码块`chunk`;
4. 然后再通过各种工具对形成的代码块进行各项处理，例如less转化为css,ES6变化ES5等操作，这种操作就叫做**打包**；
5. 打包后将生成好的资源输出出去，输出的内容就叫做**静态资源**(bandle);

在webPack看来，前端所有的资源文件(js/json/css/img/less/...)都会被作为**模块**进行处理。它将根据**模块的依赖关系**进行静态分析，打包生成对应的**静态资源**(bundle)。

webPack中有五个核心概念：

1. `Entry(入口)`:用于指示webPack以哪个文件为入口起点开始打包，分析构建内部依赖图；

2. `Output(输出)`:用于指示webPack打包后的静态资源`bundles`输出到哪里去，以及如何命名；

3. `Loader(加载器/翻译器)`:用于让webPack能够去处理那些非JavaScript或json文件(webPack自身只能处理JavaScript与json文件，非这类文件例如img,less文件，它不能处理，必须安装外部loader先进行**翻译**，翻译后webPack就能识别处理了)；

4. `Plugins(插件)`:用于让webPack执行范围更广的任务。插件的范围包括从打包、优化、压缩，一直到重新定义环境中的变量等；

5. `Mode(模式)`:用于指示webPack使用相应模式的配置，主要分为**开发模式**与**生产模式**。

   |     选项      |                             描述                             |                      特点                      |
   | :-----------: | :----------------------------------------------------------: | :--------------------------------------------: |
   | `development` | 会将`process.env.NODE_ENV`的值设为`development`，<br />启用`NamedChunksPlugin`和`NamedModulesPlugin` |   **代码本地调试运行的环境**，该环境内容简单   |
   | `production`  | 会将`process.env.NODE_ENV`的值设为`production`，<br />启用`FlagDependencyUsagePlugin`和`FlagIncluedChunkPlugin`等... | **代码优化上线运行的环境**，该环境内容比较复杂 |

### 1.2 webPack初体验

