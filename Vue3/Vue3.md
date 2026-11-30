# Vue3

[TOC]

## 一、Vue3简介

vue3.0是2020年9月18号发表的，相比于2.0，不仅性能提升更大，**打包大小**减少41%，**内存**减少54%，初次渲染快55%，更新渲染快133%，也就是**加载渲染速度**更快了。

Vue3各版本的github网址(官方)：https://github.com/vuejs/core/tags

3.0的源码也得到了升级：

+ 使用`Proxy`代替`defineProperty`实现响应式,
+ 重写`虚拟DOM`的实现和`Tree-Shaking`,
+ 拥抱了**TypeScript**，使得代码功能更强,
+ 新的特性：`Composition API`(又称组合api),例如setup配置、ref与reactive、watch与watchEffect、provide与inject...
+ 新内置组件：Fragment、Teleport、Suspense等,
+ 新的生命周期钩子、**data选项应始终被声明为一个函数**以及移除`keyCode`(不能写keyup.13表示enter)支持作为`v-on`的修饰符...

### 1.1 Vue3项目搭建

创建vue3.0的功能，可以使用之前vue2.0的`vue-cli`脚手架搭建项目，也可使用官方推荐的`Vite`创建项目。

使用`vue-cli`脚手架搭建的项目，使用的打包工具就是`webpack`。使用`vite`创建项目，使用的打包工具就是`vite`。

### 1.2 使用vue-cli创建项目

官方文档地址：https://cli.vuejs.org/zh/guide/

创建项目流程：

1. 查看`@vue/cli`版本，确保`@vue/cli`版本在4.5.0以上，才可以创建Vue3项目；

   指令：`vue --version`或者`vue -V`

2. 安装或者升级`@vue/cli`版本,最好更新到最新版本，防止创建项目出问题;

   如果担心以前安装版本影响，可以先卸载 `npm uninstall -g @vue/cli`,然后再安装最新版本

   指令:`npm install -g @vue/cli`

3. 创建项目，跟vue2项目一样，只是选择Vue3选项即可；

   指令：`vue create vue3_test`

   如果出现问题，可能就是nodejs版本太低，需要升级到14版本以上

   ![image-20261109155808297](./assets/image-20261109155808297.png)

   没有出现问题就会出现如下界面：

   ![image-20261109160827180](./assets/image-20261109160827180.png)

4. 启动项目(跟vue2一样):

   指令：`cd vue3_test` + `npm run serve`

   启动时如果遇到如下错误：

   ![image-20261109151930837](./assets/image-20261109151930837.png)
   
   就把`提示路径`下的`package.json`中的`"type": "module"`配置删除。如果还无法解决问题，建议重新安装`@vue/cli`版本与npm的版本，然后重新创建项目。
   
   如果项目启动成功，页面如下跟之前的vue2页面是一样的：
   
   ![image-20261109161250680](./assets/image-20261109161250680.png)
   
   

### 1.3 Vite简介

`vite`是**新的前端构建工具**，其官网地址为：https://vitejs.cn。

vite对比vue-cli的优势如下：

+ 开发环境中，**无需打包操作**，可以快速冷启动(实际效果就是启动项目很快，一般几秒就行)；

+ 轻量快速的热重载(HMR),实现极速的服务启动;

+ 对`Typescript`、`jsx`、`css`等都支持直接使用；

+ 真正的按需编译、不用再等待整个应用的编译完成。

`vue-cli`是基于**webpack核心**进行编译的，其中**webpack构建**与**vite构建**对比如下:

**webpack构建**，注意黄色框选部分

![image-20261108145533500](./assets/image-20261108145533500.png)

**vite构建**

![image-20261108145718444](./assets/image-20261108145718444.png)

### 1.4 vite构建vue3项目

要使用vite构建vue3项目，只需要在电脑中安装好node.js工具

安装node.js工具，该工具是开源免费的，直接在其官网下载安装包或压缩包安装即可

官网地址：https://nodejs.org/zh-cn

安装完nodejs，只需要在cmd中执行`npm -v`

![image-20261108145802544](./assets/image-20261108145802544.png)

vite创建vue3项目流程：

1. 执行一个指令就可创建vue3.0项目 `npm create vue@lastest`

   > 补充
   >
   > windows中**在特定文件夹下打开CMD的方法**：
   >
   > 1. 在文件夹空白处单击鼠标右键，选择“在此处打开命令窗口”选项。
   > 2. 或者在路径栏输入“cmd”并回车

2. 创建过程中会遇到各种选择，创建最简洁的vue3.0项目，只勾选一个即可，其他功能后面会详细说明

   ![image-20261108145906951](./assets/image-20261108145906951.png)

3. 项目创建成功，最开始要执行一次`npm install`指令，它是用于安装项目依赖的内容，跟java中maven管理java依赖差不多。然后执行run指令就可在网页中查看到最基本的页面。

   ![image-20261108145920561](./assets/image-20261108145920561.png)

   对比执行`npm install`指令前后项目内容的变化

   ![image-20261109173036398](./assets/image-20261109173036398.png)

4. 运行指令 `npm run dev`,成功的效果如下，`q`指令就可直接退出项目运行，其配置指令依然在`package.json`文件中

   ```json
   {
     "name": "vue3_app",
     "version": "0.0.0",
     "scripts": {
       "dev": "vite",
       "build": "vite build"
     },
     "dependencies": {
       "vue": "^3.0.4"
     },
     "devDependencies": {
       "vite": "^1.0.0-rc.13",
       "@vue/compiler-sfc": "^3.0.4"
     }
   }
   ```

   > 注意：这个与`@vue/cli`脚手架的指令不同，不再是`serve`而是`dev`

   ![image-20261108145952781](./assets/image-20261108145952781.png)

如果不想做各种选择，只需执行默认配置,创建项目流程如下：

1. 创建项目 指令:`npm init vite-app vue3_app`
2. 进入项目并安装依赖 指令：`cd vue3_app`+`npm install`
3. 运行项目：`npm run dev`

![image-20261109163718864](./assets/image-20261109163718864.png)

对比`@vue/cli`脚手架创建的项目启动速度与`vite`创建项目的启动速度,开两个cmd窗口进行比较，会发现vite启动速度快很多。

### 1.5 分析对比项目结构

核心是对比vue2和vue3项目，vite项目内容只是附带。

![image-20261109175902960](./assets/image-20261109175902960.png)

对比`public`目录

![image-20261109180148808](./assets/image-20261109180148808.png)

对比`src`目录

![image-20261109180406514](./assets/image-20261109180406514.png)

`node_modules`中的内容不用对比，vue2与vue3差别不大，vite中内容更少更简洁。

对比main.js文件

![image-20261109181103241](./assets/image-20261109181103241.png)

详细分析Vue3中的`main.js`文件

```js
//引入的不再是Vue构造函数，而是一个名为createApp的工厂函数
import { createApp } from "vue";
import App from "./App.vue";

//工厂函数首字母小写，且不需要使用new去调用
//注意这里是mount方法，而不是$mount方法
// createApp(App).mount("#app");
//打印工厂函数创建的实例对象app，类似于之前Vue2中的vm,但app比vm更"轻",也就是app中属性与方法比vm中少
const app = createApp(App);
console.log(app);
//挂载
app.mount("#app");

//1秒后自动卸载app实例
setTimeout(() => {
  //卸载
  app.unmount();
}, 1000);
//vue2中的写法
// const vm = new Vue({
//   render: (h) => h(App)
// }).$mount("#app");
```

打印的app实例就是一个对象，其内容如下：

![image-20261109182503881](./assets/image-20261109182503881.png)

`main.js`文件不兼容Vue2的写法,因为无法引入Vue构造函数

```js
//引入的不再是Vue构造函数，而是一个名为createApp的工厂函数
import Vue from "vue";
import App from "./App.vue";

//vue2中的写法，直接报错
console.log(Vue); //undefined
const vm = new Vue({
  render: (h) => h(App)
}).$mount("#app");

```

修改`vue.config.js`文件，关闭语法检查，防止一个变量没用也会报错的问题。

```js
const { defineConfig } = require("@vue/cli-service");
module.exports = defineConfig({
  transpileDependencies: true,
  //关闭语法检查
  lintOnSave: false
});
```

最后分析`APP.vue`文件

![image-20261109184002872](./assets/image-20261109184002872.png)

### 1.6 安装Vue3的开发者工具

由于vue3版本和vue2版本不同，因此开发者工具也是不一样的。可以直接在线安装，也可以下载好插件文件然后拖入安装。

![image-20261109184527661](./assets/image-20261109184527661.png)

安装完成后的效果

![image-20261109185902799](./assets/image-20261109185902799.png)

## 二、常用Composition API

所谓`composition api`就是组合式api。

官方文档：https://cn.vuejs.org/guide/introduction.html

### 2.1 初识setup

`setup`是vue3.0中一个新的配置项，值为一个函数。它是所有`composition API`表演的舞台。

组件中所用到的**数据**、**方法**、**计算属性**、**监视属性**、**生命周期函数**等内容，均要配置在`setup`中。

setup函数有两种返回值：

1. 若返回一个对象，则对象中的属性、方法，在模板中均可以直接使用。(重点关注)
2. 若返回一个渲染函数，则可以自定义渲染内容。

案例:setup最简单的使用，删除默认项目中的内容，只使用`APP.vue`组件

```vue
<template>
  <h1>Vue3开始</h1>
  <!-- 模板中直接读取返回对象中的内容 -->
  <h2>姓名:{{ xingming }}</h2>
  <h2>年龄:{{ age }}</h2>
  <button @click="sayHello">说话</button>
</template>

<script>
//引入渲染函数
import { h } from "vue";
export default {
  name: "App",
  //此处只是测试一下setup，暂时不考虑响应式的问题
  setup: function () {
    // 数据
    let name = "张三";
    let age = 12;

    //方法
    function sayHello() {
      //访问数据不需要再使用this,同一个函数中可直接访问
      alert(`我是${name},我${age}岁`);
    }

    //返回一个对象(常用)
    return {
      //完整写法，下面是简写
      xingming: name,
      age,
      sayHello,
    };

    //返回一个渲染函数h,h函数有两个参数,第一个是要渲染的元素,第二是元素中的内容(不常用)
    //h的使用跟vue2使用方式是一样的，渲染内容会替换模板中的所有内容
    // return () => {
    //   return h("h1", "Vue3");
    // };
  },
};
</script>
```

运行效果

![image-20261110115147590](./assets/image-20261110115147590.png)

> [!TIP]
>
> 注意：1.尽量不要与vue2的配置混用，虽然能成功运行但依然会有问题：
>
> + vue2配置的(data、methods、computed...)可以访问到setup中配置的属性与方法；
>
> + 但setup中不能访问到vue2配置的(data、methods、computed...),最新版本的vue3可以访问了；
>
> + 如果有重名的内容，setup中配置的优先，最新版本的vue3变为data中优先。
>
>   2.`setup`不能是一个`async`函数，因为返回值不再是return的对象，而是`promise对象`，模板看不到return对象中的属性。(后期如果使用`Suspense`组件和**异步引入组件**，就可以返回一个`promise对象`)

案例：测试vue2与vue3混用的问题

```vue
<template>
  <h1>Vue3开始</h1>
  <!-- 模板中直接读取返回对象中的内容 -->
  <h2>姓名:{{ xingming }}</h2>
  <h2>年龄:{{ age }}</h2>
  <button @click="sayHello">说话</button>

  <h2>sex:{{ sex }}</h2>
  <h2>a:{{ a1 }}</h2>
  <button @click="sayHi">vue2说话</button>
  <button @click="test1">vue2的test1</button>
  <button @click="test2">vue3的test2</button>
</template>

<script>
import { h } from "vue";
export default {
  name: "App",
  // vue2写法
  data() {
    return {
      sex: "男",
      a1: 300,
    };
  },
  methods: {
    sayHi() {
      alert("这是vue2的方法");
    },
    test1() {
      console.log(this.sex);
      //vue2读取vue3配置的内容,运行结果是完全可以用的
      console.log(this.xingming);
      console.log(this.age);
      this.sayHello();
    },
  },
  //此处只是测试一下setup，暂时不考虑响应式的问题
  //不允许写成 async setup:function(){...}，这样写后读取返回对象的内容需要使用.then
  setup: function () {
    // 数据
    let name = "张三";
    let age = 12;
    //vue2与vue3同名内容
    let a1 = 200;

    //方法
    function sayHello() {
      //访问数据不需要再使用this,同一个函数中可直接访问
      alert(`我是${name},我${age}岁`);
    }

    function test2() {
      //读取vue3的内容
      console.log(name);
      console.log(age);
      //读取vue2的内容
      console.log(this.sex);
      this.sayHi();
      console.log(this);
    }
    //返回一个对象(常用)
    return {
      //完整写法，下面是简写
      xingming: name,
      age,
      sayHello,
      test2,
      a1,
    };

    //返回一个渲染函数h,h函数有两个参数,第一个是要渲染的元素,第二是元素中的内容(不常用)
    // return () => {
    //   return h("h1", "Vue3");
    // };
  },
};
</script>
```

### 2.2 ref函数

ref函数的作用是定义一个响应式的数据。语法是`const xxx=ref(initValue)`。

+ 创建一个包含响应式数据的引用对象(reference对象)；
+ JS中操作数据方式：`xxx.value`；
+ 模板中读取数据：不需要`.value`,直接读取`{{xxx}}`即可。

`ref函数`加工完的数据本质是一个对象，该函数既使用了vue2的`get`与`set`实现数据劫持，又实现了数据代理。只是值的名称变为了`value`。

ref创建对象的构造函数是`RefImpl`构造函数,单词全称reference引用、implement实现。因此该构造函数实现的实例全名叫**引用实现的实例**,简称**引用对象**。

**案例：ref创建响应式数据**

```vue
<template>
  <h1>ref函数</h1>
  <!-- 模板中直接读取返回对象中的内容 -->
  <!-- 不使用.value就能读取到ref对象上的内容。
       vue3检查到数据是refImpl对象时就会自动添加.value，如果你写了.value反而读取不到数据 -->
  <!-- <h2>姓名:{{ name.value }}</h2> -->
  <h2>姓名:{{ name }}</h2>
  <h2>年龄:{{ age }}</h2>
  <button @click="changeInfo">修改信息</button>
</template>

<script>
//引入ref函数
import { ref } from "vue";
export default {
  name: "App",
  setup: function () {
    // 非响应式数据
    // let name = "张三";
    // let age = 12;
    //响应式数据
    let name = ref("张三");
    let age = ref(18);

    function changeInfo() {
      //要修改数据，就必须通过value获取
      name.value = "李四";
      age.value = 20;
      console.log(name, age); //打印ref函数对象 RefImpl构造函数 reference引用 implement实现
    }
    //返回一个对象(常用)
    return {
      name,
      age,
      changeInfo,
    };
  },
};
</script>
```

refImpl对象实例内容

![image-20261110131805842](./assets/image-20261110131805842.png)

**案例：ref处理对象数据类型**

```vue
<template>
  <h1>ref函数</h1>
  <!-- 模板中直接读取返回对象中的内容 -->
  <!-- 不使用.value就能读取到ref对象上的内容。
       vue3检查到数据是refImpl对象时就会自动添加.value，如果你写了.value反而读取不到数据 -->
  <!-- <h2>姓名:{{ name.value }}</h2> -->
  <h2>姓名:{{ name }}</h2>
  <h2>年龄:{{ age }}</h2>
  <h3>工作类型:{{ job.type }}</h3>
  <h3>工作薪资:{{ job.salary }}</h3>
  <h3>对象嵌套:{{ job.a.b }}</h3>
  <button @click="changeInfo">修改信息</button>
</template>

<script>
//引入ref函数
import { ref } from "vue";
export default {
  name: "App",
  setup: function () {
    //响应式数据
    //ref绑定简单类型数据
    let name = ref("张三");
    let age = ref(18);
    //ref绑定对象数据类型
    let job = ref({
      type: "前端工程师",
      salary: "30K",
      a: {
        b: 13,
      },
    });
    function changeInfo() {
      //要修改数据，就必须通过value获取
      name.value = "李四";
      age.value = 20;
      //修改复杂数据类型
      job.value.type = "后端工程师";
      job.value.salary = "40K";
      job.value.a.b = 200;
      //并不是refImpl对象嵌套实现的，job.value.type.value写法错误
      console.log(job); //RefImpl实例对象
      console.log(job.value); //Proxy(Object) {type: '后端工程师', salary: '40K',a:{...}} 代理实例对象，实现对象内数据响应式
    }
    //返回一个对象(常用)
    return {
      name,
      age,
      changeInfo,
      job,
    };
  },
};
</script>
```

![image-20261110140002597](./assets/image-20261110140002597.png)

总结：ref函数接收的数据既可以是基本类型，也可以是对象类型：

+ 基本类型的数据响应式依然是靠`object.defineProperty()`的get与set实现的；
+ 对象类型的数据响应式是求助内部Vue3的一个新函数：`reactive`函数实现Proxy对象完成的。

### 2.3 reactive函数

**reactive(翻译为响应式)**函数的作用是定义一个**对象类型**的响应式数据(基本类型不要用它，会出错，使用ref函数即可)。

其语法为`const proxy=reactive(被代理的对象)`接收一个对象(或数组)，返回一个**代理对象**(**Porxy的实例对象**)。

reactive定义的响应式数据是**深层次的**，也就是不管嵌套多少层都是响应式的。

reactive函数内部是基于**ES6的Proxy**实现的，通过代理对象操作源对象内部数据都是响应式的。

案例:简单使用`reactive`函数

```vue
<template>
  <h1>reactive函数</h1>
  <!-- 模板中直接读取返回对象中的内容 -->
  <!-- 不使用.value就能读取到ref对象上的内容。
       vue3检查到数据是refImpl对象时就会自动添加.value，如果你写了.value反而读取不到数据 -->
  <!-- <h2>姓名:{{ name.value }}</h2> -->
  <h2>姓名:{{ name }}</h2>
  <h2>年龄:{{ age }}</h2>
  <h3>工作类型:{{ job.type }}</h3>
  <h3>工作薪资:{{ job.salary }}</h3>
  <h3>爱好:{{ hobby }}</h3>
  <h3>对象嵌套:{{ job.a.b }}</h3>
  <button @click="changeInfo">修改信息</button>
</template>

<script>
//引入ref与reactive函数
import { ref, reactive } from "vue";
export default {
  name: "App",
  setup: function () {
    //响应式数据
    //ref绑定简单类型数据
    let name = ref("张三");
    let age = ref(18);

    //reactive处理普通类型数据，会报错
    // let number=reactive(666);

    //reactive处理对象类型数据
    let job = reactive({
      type: "前端工程师",
      salary: "30K",
      a: {
        b: 13,
      },
    });

    // reactive处理数组对象类型
    let hobby = reactive(["抽烟", "喝酒", "烫头"]);

    function changeInfo() {
      //要修改数据，就必须通过value获取
      name.value = "李四";
      age.value = 20;
      //修改复杂数据类型，不再需要使用value读取
      job.type = "后端工程师";
      job.salary = "40K";
      job.a.b = 200;

      //vue3可以修改数组数据
      //vue2中修改数组数据，必须使用重写的数组splice方法或者Vue.set方法与vm.$set方法
      hobby[0] = "学习";
      console.log(job); //Proxy实例对象
      console.log(hobby); //Proxy实例对象 注意会把数组索引作为对象属性名：Proxy(Array) {0: '学习', 1: '喝酒', 2: '烫头'}
    }
    //返回一个对象(常用)
    return {
      name,
      age,
      changeInfo,
      job,
      hobby,
    };
  },
};
</script>
```

案例:利用`reactive`函数可以处理深层对象原理的优化写法，利用一个对象person包裹数据

```vue
<template>
  <h1>reactive函数</h1>
  <h2>姓名:{{ person.name }}</h2>
  <h2>年龄:{{ person.age }}</h2>
  <h3>工作类型:{{ person.job.type }}</h3>
  <h3>工作薪资:{{ person.job.salary }}</h3>
  <h3>爱好:{{ person.hobby }}</h3>
  <h3>对象嵌套:{{ person.job.a.b }}</h3>
  <button @click="changeInfo">修改信息</button>
</template>

<script>
//引入reactive函数
import { reactive } from "vue";
export default {
  name: "App",
  setup: function () {
    //高级写法
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        type: "前端工程师",
        salary: "30K",
        a: {
          b: 13,
        },
      },
      hobby: ["抽烟", "喝酒", "烫头"],
    });

    function changeInfo() {
      person.name = "李四";
      person.age = 20;

      person.job.type = "后端工程师";
      person.job.salary = "40K";
      person.job.a.b = 200;
      person.hobby[0] = "学习";
    }
    //返回一个对象(常用)
    return {
      person,
      changeInfo,
    };
  },
};
</script>
```

对比reactive和ref:

+ 从定义数据角度：

  + ref用来定义**基本类型数据**；

  + reactive用来定义**对象(或数组)类型数据**；

    > 备注：ref也可以用来定义**对象(或数组)类型数据**，它内部会自动通过`reactive`转为**代理对象**。

+ 从原理角度：

  + ref通过`Object.defineProperty()`的`get`与`set`来实现响应式(数据劫持)；
  + reactive通过使用`Proxy`来实现响应式(数据劫持)，并通过`Reflect`操作**源对象**内部的数据。

+ 从使用角度：

  + ref定义的数据：操作数据**需要**`.value`,读取数据时模板中直接读取**不需要**`.value`;
  + reactive定义的数据：操作数据与读取数据**均不需要**`.value`。

### 2.4 Vue3响应式原理

#### 2.4.1 Vue2与Vue3响应式对比

**Vue2响应式原理：**

+ 对象类型：通过`Object.defineProperty()`对属性的读取、修改进行拦截(数据劫持)；

  ```js
  Object.defineProperty(data,'count',{
  	get(){},
  	set(){}
  })
  ```

+ 数组类型：通过重写更新数组的一系列方法来实现拦截。(对数组的变更方法进行了包裹)。

+ 存在问题：新增属性、删除属性，界面不会更新。不能直接通过下标修改数组，界面不会自动更新。

  ```vue
  <template>
    <div>
      <h1>Vue2响应式原理</h1>
      <h2 v-show="person.name">姓名:{{ person.name }}</h2>
      <h2>年龄:{{ person.age }}</h2>
      <h2 v-show="person.sex">性别:{{ person.sex }}</h2>
      <h3>爱好:{{ person.hobby }}</h3>
      <button @click="addSex">添加一个sex属性</button>
      <button @click="deleteName">删除name属性</button>
      <button @click="updatehobby">修改数组内容</button>
    </div>
  </template>
  
  <script>
  import Vue from "vue";
  export default {
    name: "App",
    data() {
      return {
        person: {
          name: "张三",
          age: 18,
          hobby: ["抽烟", "喝酒", "烫头"],
        },
      };
    },
    methods: {
      addSex() {
        //错误新增属性方式
        // console.log(this.person.sex);
        // this.person.sex = "女";
        // console.log(this.person.sex);
        //正确新增属性的两种方式
        this.$set(this.person, "sex", "女");
        // Vue.set(this.person, "sex", "女");
      },
      deleteName() {
        //错误删除
        // console.log(this.person.name);
        // delete this.person.name;
        // console.log(this.person.name);
        //正确删除的两种方式
        this.$delete(this.person, "name");
        // Vue.delete(this.person, "name");
      },
      updatehobby() {
        //错误修改
        // console.log(this.person.hobby[0]);
        // this.person.hobby[0] = "逛街";
        // console.log(this.person.hobby[0]);
        //正确修改的两种方式
        // this.$set(this.person.hobby, 0, "逛街");
        this.person.hobby.splice(0, 1, "逛街");
      },
    },
  };
  </script>
  ```

+ Vue3中不存在Vue2中的问题,新增、删除、修改属性都可以直接操作对象。

  ```vue
  <template>
    <h1>reactive函数</h1>
    <h2 v-show="person.name">姓名:{{ person.name }}</h2>
    <h2>年龄:{{ person.age }}</h2>
    <h2 v-show="person.sex">性别:{{ person.sex }}</h2>
    <h3>工作类型:{{ person.job.type }}</h3>
    <h3>工作薪资:{{ person.job.salary }}</h3>
    <h3>爱好:{{ person.hobby }}</h3>
    <h3>对象嵌套:{{ person.job.a.b }}</h3>
    <button @click="changeInfo">修改信息</button>
    <button @click="addSex">添加一个sex属性</button>
    <button @click="deleteName">删除一个name属性</button>
  </template>
  
  <script>
  //引入reactive函数
  import { reactive } from "vue";
  export default {
    name: "App",
    setup: function () {
      //高级写法
      let person = reactive({
        name: "张三",
        age: 18,
        job: {
          type: "前端工程师",
          salary: "30K",
          a: {
            b: 13,
          },
        },
        hobby: ["抽烟", "喝酒", "烫头"],
      });
  
      function changeInfo() {
        person.name = "李四";
        person.age = 20;
  
        person.job.type = "后端工程师";
        person.job.salary = "40K";
        person.job.a.b = 200;
        //可直接修改数组数据
        person.hobby[0] = "学习";
      }
  
      function addSex() {
        //可直接添加属性
        person.sex = "男";
      }
  
      function deleteName() {
        //可直接删除属性
        delete person.name;
      }
      //返回一个对象(常用)
      return {
        person,
        changeInfo,
        addSex,
        deleteName,
      };
    },
  };
  </script>
  ```

**Vue3响应式原理：**

+ 通过Proxy(代理)：拦截对象中任意属性的变化，包括：属性值的读写、属性的添加、属性的删除等；

+ 通过Reflect(反射)：对被代理对象(源对象)的属性进行操作；

+ MDN文档中的Proxy和Reflect的描述

  Proxy:https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Proxy

  Reflect:https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Reflect

  ```js
  new Proxy(data, {
    //拦截读取属性值
    get(target, prop) {
      return Reflect.get(target, prop);
    },
    //拦截设置属性值或添加新属性
    set(target, prop, value) {
      Reflect.set(target, prop, value);
    },
    //拦截删除属性
    deleteProperty(target, prop) {
      return Reflect.deleteProperty(target, prop);
    },
  });
  ```

#### 2.4.2 Proxy 代理

Proxy代理对象内容与源对象内容展示

![image-20261111150022079](./assets/image-20261111150022079.png)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vue3响应式原理</title>
  </head>
  <body>
    <script type="text/javascript">
      //源数据
      let person = {
        name: "张三",
        age: 18,
      };
      //#region
      //1. 模拟Vue2中实现响应式，无法直接实现监测新增属性或者删除属性
      let p = {};
      Object.defineProperty(p, "name", {
        configurable: true, //设置可删除权限
        get() {
          //有人读取name时调用
          return person.name;
        },
        set(value) {
          //有人修改name时调用
          console.log("有人修改了name属性,监测到了,去更新页面实现了响应式");
          person.name = value;
        },
      });

      Object.defineProperty(p, "age", {
        configurable: true, //可以删除
        get() {
          //有人读取age时调用
          return person.age;
        },
        set(value) {
          //有人修改age时调用
          console.log("有人修改了age属性,监测到了,去更新页面实现了响应式");
          person.age = value;
        },
      });
      //#endregion

      //模拟Vue3中实现响应式 Proxy就是代理
      //window.Proxy是window身上内置的属性,是ES6新增的内容
      //Proxy函数有两个参数，第一个是要代理的源对象，第二个是配置对象，可以为空对象，但不能不写
      //2. 这种配置可以实现对源数据增删改查监测，实现了代理，但无法实现响应式
      const p1 = new Proxy(person, {}); //p1内部的属性 {name: '张三', age: 18}

      //3. 实现响应式的写法，可以捕获到数据的增删查改的所有操作
      const p2 = new Proxy(person, {
        //这里的get能收到两个参数 target就是源对象person propName是操作的属性名
        //get是获取属性时触发 有返回值,不写就默认返回undefined
        get(target, propName) {
          console.log(target, propName);
          console.log(`有人读取了属性${propName}`);
          //返回属性值
          return target[propName];
        },
        //set方法比get多了一个参数，就是修改的值 value
        //set方法在新增属性或者修改属性时都会触发
        set(target, propName, value) {
          console.log(`有人修改了属性${propName},我要去更新界面,实现响应式`);
          //修改值
          target[propName] = value;
        },
        //删除属性时会触发该方法,有返回值,不写就默认返回undefined
        deleteProperty(target, propName) {
          console.log(`有人删除了属性${propName},我要去更新界面,实现响应式`);
          //删除源对象的属性，记得要返回删除结果，该结果也是该方法的返回值
          return delete target[propName];
        },
      });
    </script>
  </body>
</html>
```

![image-20261111152137510](./assets/image-20261111152137510.png)

#### 2.4.3 Reflect 反射

`Reflect`的作用可以操作对象上任意属性，但没有直接读取方式简洁

```js
//读取对象上属性的两种方式
//方式一 直接读取
console.log(person.age);
//修改数据
person.age = 20;
//新增属性
person.sex = "男";
//删除属性
delete person

//方式二 借助Reflect读取 window.Reflect也是ES6新增的内置属性
console.log(Reflect.get(person, "age"));
//修改数据 返回值是true或者false
console.log(Reflect.set(person, "age", 22));
//新增属性 返回值是true或者false
console.log(Reflect.set(person, "sex", "女"));
//删除属性 返回值是true或者false
console.log(Reflect.deleteProperty(person, "sex"));
```

`Reflect`也有自己的优势,对于框架封装来说更代码简洁。

通过`Object.defineProperty`去操作同名属性会容易报错使得不得不使用`try-catch`，而通过`Reflect.defineProperty`去操作

同名属性不会报错，使用返回值就可以判断,这样让`try-catch`更少框架代码更简洁。

```js
//虽然报错能看到问题，但对于框架来说问题很大，每一个错误都需要使用try-catch捕获，这样代码太冗杂
let obj = { a: 1, b: 2 };
try {
  Object.defineProperty(obj, "a", {
    get() {
      return 19;
    },
  });
  // 同名会覆盖上边的内容，老版本的js会报错，且以上边的为主
  Object.defineProperty(obj, "a", {
    get() {
      return 20;
    },
  });
} catch (error) {
  console.log(error);
const x1 = Reflect.defineProperty(obj, "a", {
  get() {
    return 19;
  },
});
console.log(x1); //true
//同名会覆盖前面的属性，老版本不会报错，且以上边的为主
const x2 = Reflect.defineProperty(obj, "a", {
  get() {
    return 20;
  },
});
console.log(x2); //if (x2) {
  console.log("代码2执行成功");
} else {
  console.log("代码2执行失败");
}
console.log("@@@");
```

Vue3中响应式就是使用`Reflect`代替直接读取数据。

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vue3响应式原理</title>
  </head>
  <body>
    <script type="text/javascript">
      //源数据
      let person = {
        name: "张三",
        age: 18,
      };
        
      //#region
      //Vue3实现响应式的写法雏形，
      const p = new Proxy(person, {
        //这里的get能收到两个参数 target就是源对象person propName是操作的属性名
        //get是获取属性时触发 有返回值,不写就默认返回undefined
        get(target, propName) {
          console.log(target, propName);
          console.log(`有人读取了属性${propName}`);
          //返回属性值
          //   return target[propName];
          //使用Reflect代替默认读取值
          return Reflect.get(target, propName);
        },
        //set方法比get多了一个参数，就是修改的值 value
        //set方法在新增属性或者修改属性时都会触发
        set(target, propName, value) {
          console.log(`有人修改了属性${propName},我要去更新界面,实现响应式`);
          //修改值
          //   target[propName] = value;
          Reflect.set(target, propName, value);
        },
        //删除属性时会触发该方法,有返回值,不写就默认返回undefined
        deleteProperty(target, propName) {
          console.log(`有人删除了属性${propName},我要去更新界面,实现响应式`);
          //删除源对象的属性，记得要返回删除结果，该结果也是该方法的返回值
          //   return delete target[propName];
          return Reflect.deleteProperty(target, propName);
        },
      });
      //#endregion
    </script>
  </body>
</html>
```

### 2.5 setup两个注意点

要了解setup的内容，先扩展一下vue2实例vm(或vc)上的知识点

父组件`App.vue`内容

```vue
<template>
  <div class="app">
    <h1>我是Vue2的内容</h1>
    <!-- 组件传递两个数据 -->
    <MyDemo msg="你好" school="北大">
      <span>插槽1的内容</span>
      <!-- 具名插槽 -->
      <template slot="aa">
        <span>插槽2的内容</span>
      </template>
    </MyDemo>
  </div>
</template>

<script>
import MyDemo from "./components/MyDemo.vue";
export default {
  name: "App",
  components: {
    MyDemo,
  },
};
</script>

<style>
.app {
  background-color: gray;
  padding: 10px;
}
</style>

```

子组件`MyDemo.vue`内容

```vue
<template>
  <div class="mydemo">
    <h1>我是Vue2的MyDemo组件内容</h1>
    {{ msg }}
    {{ $attrs.school }}
    <slot></slot>
    <slot name="aa"></slot>
  </div>
</template>

<script>
export default {
  name: "MyDemo",
  //props只接收一个数据，接收的优势是可以对接收类型做出限制
  props: ["msg"],
  mounted() {
    console.log(this);
  },
};
</script>

<style>
.mydemo {
  background-color: orange;
  padding: 10px;
}
</style>
```

`$attrs`的作用,未使用`props`接收的数据会保存在其中。

![image-20261111175631089](./assets/image-20261111175631089.png)

`$slots`作用是接收父组件传递过来的虚拟DOM节点`Vnode`，所谓虚拟节点就是没渲染到实际页面的标签内容。

![image-20261111180559738](./assets/image-20261111180559738.png)

setup的两个关键点：

1. setup执行的时机是在`beforeCreate`之前执行一次，this是`undefined`。

2. setup的参数：

+ **props**:值为对象，包含组件**外部传递**过来并且组件**内部声明**接收了的属性；
+ **context**:上下文对象，其中包含
  + `attrs`:值为对象，包含组件外部传递过来，但没有**props**配置中声明的属性，相当于`this.$attrs`;
  + `slots`:接收到的插槽内容，相当于`this.$slots`;
  + `emit`:分发自定义事件的函数，相当于`this.$emit`，vue3需要使用`emits`声明接收自定义事件。

具体案例`APP.vue`文件

```vue
<template>
  <Demo @hello="showHelloMsg" msg="你好" school="北大">
    <span>插槽内容1</span>
    <!-- 新版vue已经移除slot写法，必须使用v-slot才会生效 -->
    <!-- 
      <template slot="aa">
        <span>插槽内容2</span>
      </template> 
     -->
    <template v-slot:aa>
      <span>插槽内容2</span>
    </template>
  </Demo>
</template>

<script>
//引入Demo组件
import Demo from "./components/Demo.vue";

export default {
  name: "App",
  components: { Demo },
  setup() {
    function showHelloMsg(value) {
      alert(`你好啊，触发了hello事件，我收到的参数是${value}!`);
    }
    return {
      showHelloMsg,
    };
  },
};
</script>
```

`Demo.vue`文件

```vue
<template>
  <h1>setup两个注意点</h1>
  <h2>姓名:{{ person.name }}</h2>
  <h2>年龄:{{ person.age }}</h2>
  <!-- 测试自定义事件 -->
  <button @click="test">测试hello事件</button>
</template>

<script>
//引入reactive函数
import { reactive } from "vue";
export default {
  name: "Demo",
  //不使用props接收传递数据，就会报警告,少一个都不行，多了则不会报错
  props: ["msg", "school", "a"],
  //只接收一个属性测试attrs
  //   props: ["msg"],
  //Vue3需要接收自定义事件
  emits: ["hello"],
  //1. 测试setup与beforeCreate谁先执行，结果是setup先
  beforeCreate() {
    console.log("beforeCreate开始执行");
  },
  //2.setup能接收到两个参数，props用来接收父组件传递的数据
  setup(props, context) {
    console.log("setup开始", this); //this是undefined
    //props接收的内容：传递数据的代理对象 Proxy(Object) {msg: '你好', school: '北大', a: undefined}
    console.log(props);
    //3. context是一个对象，其内部有三个内容是重要的attrs、emit、slots
    console.log(context);
    //attrs相当于vue2中的$attrs
    console.log("attrs----", context.attrs); //Proxy(Object){school: '北大'}
    //slots相当于vue2中的$slots default就是默认插槽 aa是具名插槽的内容
    console.log("slots----", context.slots); //Proxy(Object) {_: 1, aa: ƒ, default: ƒ}

    //高级写法
    let person = reactive({
      name: "张三",
      age: 18,
    });

    //emit相当于vue2中的$emit，用于触发自定义事件hello 传递参数666
    function test() {
      context.emit("hello", 666);
    }
    //返回一个对象(常用)
    return {
      person,
      test,
    };
  },
};
</script>
```

### 2.6 computed 计算属性函数

与Vue2中的computed配置功能一致，都是根据已有的数据算出新数据返回，写法也差不多。

```vue
<template>
  <div>
    <h1>一个人的信息</h1>
    姓: <input type="text" v-model="person.firstName" />
    <br />
    名: <input type="text" v-model="person.lastName" />
    <br />
    <span>全名:{{ person.fullName }}</span>
    <br />
    可修改全名：<input type="text" v-model="person.fullName" />
  </div>
</template>

<script>
//引入computed函数
import { reactive, computed } from "vue";
export default {
  name: "Demo",
  //Vue2计算属性的写法，有效果但Vue3中不建议这样写
  // computed: {
  //   fullName() {
  //     return this.person.firstName + "-" + this.person.lastName;
  //   },
  // },
  setup() {
    //高级写法
    let person = reactive({
      firstName: "张",
      lastName: "三",
    });

    //Vue3计算属性函数，参数是一个回调函数或对象
    //1. 计算属性——简写(没有考虑计算属性被修改的情况)
    //fullName放到person对象上更好
    // person.fullName = computed(() => {
    //   return person.firstName + "-" + person.lastName;
    // });

    //2. 计算属性——完整写法(考虑读和写)
    person.fullName = computed({
      get() {
        return person.firstName + "-" + person.lastName;
      },
      set(value) {
        const nameArr = value.split("-");
        person.firstName = nameArr[0];
        person.lastName = nameArr[1];
      },
    });
    //返回一个对象(常用)
    return {
      person,
    };
  },
};
</script>
```

### 2.7 watch 监视属性函数

与Vue2中的watch配置功能一致。但配置方式与Vue2有很大不同。其中配置有两个小坑：

+ 监视**reactive定义**的响应式数据时：**oldValue是无法获取正确的值**、且会**强制开启深度监视**（deep配置失效）；
+ 监视**reactivef定义**的响应式数据中某个属性时：deep配置有效。

```vue
<template>
  <div>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click="sum++">点击加1</button>
    <hr />
    <h2>当前的信息为:{{ msg }}</h2>
    <button @click="msg += '!'">点击加!</button>
    <hr />
    <h2>姓名：{{ person.name }}</h2>
    <h2>年龄：{{ person.age }}</h2>
    <h2>薪资：{{ person.job.j1.salary }}K</h2>
    <button @click="person.name += '@'">修改姓名</button>
    <button @click="person.age++">修改年龄</button>
    <button @click="person.job.j1.salary++">修改薪资</button>
    <hr />
    <h2>姓名2：{{ person2.name }}</h2>
    <h2>年龄2：{{ person2.age }}</h2>
    <h2>薪资2：{{ person2.job.j1.salary }}K</h2>
    <button @click="person2.name += '&'">修改姓名</button>
    <button @click="person2.age++">修改年龄</button>
    <button @click="person2.job.j1.salary++">修改薪资</button>
  </div>
</template>

<script>
//引入watch函数
import { ref, reactive, watch } from "vue";
export default {
  name: "Demo",
  //Vue2中的watch，也是有效但不建议在Vue3中这样写
  watch: {
    //简单写法
    // sum(newValue, oldValue) {
    //   console.log("sum的值变化了", newValue, oldValue);
    // },
    //完整写法
    // sum: {
    //   immediate: true, //开始默认执行一次
    //   deep: true, //开启深度监视
    //   handler(newValue, oldValue) {
    //     console.log("sum的值变化了", newValue, oldValue);
    //   },
    // },
  },
  setup() {
    let sum = ref(0);
    let msg = ref("你好");
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });

    let person2 = ref({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });
    //Vue3中watch的写法，也是一个函数,第一个参数是要监视的属性，第二个参数是回调函数,第三个参数是对象，用于配置特定属性(可不写)
    //本质上Vue3中的写法相当于把handler单独提取出来了
    //情况一：监视ref所定义的一个响应式数据，数据是简单类型
    watch(sum,(newValue, oldValue) => {
        console.log("sum的值变化了", newValue, oldValue);
      },{ immediate: true, deep: true }
    );

    //情况二：监视ref所定义的多个响应式数据，数据是简单类型,可以写多个watch(vue2不行)
    watch(msg, (newValue, oldValue) => {
      console.log("msg的值变化了", newValue, oldValue);
    });
    //也可写数组，newValue与oldValue值是数组，数据位置就对应监视属性配置的位置
    watch([sum, msg], (newValue, oldValue) => {
      console.log("sum或msg的值变化了", newValue, oldValue);
    });

    //情况三：监视reactive所定义的一个响应式数据，数据是对象类型
    //问题1出现：newValue和oldValue值都是最新的，无法获得正确的oldValue，产生的原因就是reactive定义的数据是实时响应式数据
    watch(person, (newValue, oldValue) => {
      console.log("person的值变化了", newValue, oldValue);
    });

    //读取ref定义的响应式数据，数据是对象类型，有两种方式，
    // 一种是直接读取.value值，这样就与上边的读取reactive是一样的，
    // 问题2出现：reactive是强制开启深度监视的,无法关闭
    watch(person2.value,(newValue, oldValue) => {
        console.log("person2的值变化了", newValue, oldValue);
      },{ deep: false }
    );

    //二是开启深度监视，因为ref是实现原理是Object.defineProperty，这种数据默认是没有深度监视的，
    // 因此它只监视person2这个对象变化，内部的value值变化是无法监视的
    watch(person2,(newValue, oldValue) => {
        console.log("person2的值变化了", newValue, oldValue);
      },{ deep: true }
    );

    //情况四：监视reactive所定义的一个响应式数据中的某一个属性,必须使用函数返回值的方式才能监视，这种写法oldValue正常
    //watch默认只能监视ref、reactive对象或者数组类型的值
    watch(() => person.age,(newValue, oldValue) => {
        console.log("person中的age的值变化了", newValue, oldValue);
      }
    );

    //情况五：监视reactive所定义的一个响应式数据中的某些属性,必须使用函数返回值的方式才能监视
    watch([() => person.name, () => person.age], (newValue, oldValue) => {
      console.log("person中的name与age的值变化了", newValue, oldValue);
    });

    //特殊情况,这种必须开启深度监视，否则只会监视job本身的变化，其内部的变化无法监视，这种写法oldValue无效
    watch(()=>person.job, (newValue, oldValue) => {
      console.log("person中的job值变化了", newValue, oldValue);
    },{deep:true});//此处由于监视的是reactive所定义的对象中的某个属性，所以deep配置有效
    //返回一个对象(常用)
    return {
      sum,
      msg,
      person,
      person2,
    };
  },
};
</script>
```

watch监视时的`.value`问题。监视ref数据时：

+ 基本数据类型不用`.value`，这样就是监视**RefImpl对象**内部的所有属性,如果使用就会报错，因为`.value`后就直接获取到变量的值，这是字面量无法监视；
+ 对象数据类型就要`.value`,不使用就只能监视最外层对象的变化，内层变化无法监视，只能开启`deep`或`.value`变为**reactive数据**。

### 2.8 watchEffect函数

`watch`函数的写法是既要指明**监视的属性**，也要指明**监视的回调**。

`watchEffect`函数的写法是**不用指明监视哪个属性**，监视的回调中**用到了哪个属性**(所依赖的属性)，就监视那个属性。

`watchEffect`函数有点像`computed`:

+ 但`computed`注重的是计算出来的值(**回调函数的返回值**)，所以必须要写返回值；
+ 而`watchEffect`更注重的是过程(**回调函数的函数体**)，所以不写返回值也可以；

```vue
<template>
  <div>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click="sum++">点击加1</button>
    <hr />
    <h2>当前的信息为:{{ msg }}</h2>
    <button @click="msg += '!'">点击加!</button>
    <hr />
    <h2>姓名：{{ person.name }}</h2>
    <h2>年龄：{{ person.age }}</h2>
    <h2>薪资：{{ person.job.j1.salary }}K</h2>
    <button @click="person.name += '@'">修改姓名</button>
    <button @click="person.age++">修改年龄</button>
    <button @click="person.job.j1.salary++">修改薪资</button>
  </div>
</template>

<script>
//引入watchEffect函数
import { ref, reactive, watch, watchEffect } from "vue";
export default {
  name: "Demo",
  setup() {
    let sum = ref(0);
    let msg = ref("你好");
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });

    //watch函数
    watch(sum,(newValue, oldValue) => {
        console.log("sum值发生变化", newValue, oldValue);
      },{ immediate: true }
    );

    //watchEffect函数,不配置监视属性，直接配置回调函数，且回调函数没有newValue, oldValue参数
    //watchEffect函数默认会执行一次，相当于默认开启了{ immediate: true }
    //watchEffect所指定的回调中用到的数据只要发生变化，就会直接重新执行回调
    watchEffect(() => {
      //使用了sum,sum变化时watchEffect就能监视到
      const x1 = sum.value;
      const x2 = msg.value;
      //可分辨多层级对象
      const x3 = person.job.j1.salary;
      console.log("watchEffect函数被调用");
    });

    //返回一个对象(常用)
    return {
      sum,
      msg,
      person,
    };
  },
};
</script>
```

### 2.9 Vue3生命周期

对比Vue2的生命周期图可以看到，大部分生命周期函数是一样的，只是把最后的`beforeDestroy`和`destroyed`改名为`beforeUnmount`和`unmounted(卸载)`,效果与调用时机跟之前是一样的。之所以改名就是为了与`mounted(挂载)`形成对应更好理解。

流程中还有一点区别就是，vue2的`el`是在`created`之后才去判断，而vue3是一开始就判断`el`是否有，没有就不会执行后续流程。因此vue3的`created`之后流程是没有判断`el`的流程。

![image-2222](./assets/image-2222.png)



Vue3中可以继续使用Vue2中的生命周期函数，但有两个被改名：

+ `beforeDestroy`改名为`beforeUnmount`；
+ `destroyed` 改名为`unmounted(卸载)`。

Vue3提供的Composition API形式的生命周期函数与Vue2对应如下：

+ `beforeCreate`===>没有，`setup()`代替;
+ `created`===>没有，`setup()`代替;
+ `beforeMount`===>`onBeforeMount`;
+ `mounted`===>`onMounted`;
+ `beforeUpdate`===>`onBeforeUpdate`;
+ `updated`===>`onUpdated`;
+ `beforeUnmount`===>`onBeforeUnmount`;
+ `unmounted`===>`onUnmounted`;

案例：验证生命周期函数

`App.vue`文件内容

```vue
<template>
  <button @click="isShowDemo = !isShowDemo">切换隐藏/显示</button>
  <!-- v-if为假时会卸载其对应的内容-->
  <Demo v-if="isShowDemo"> </Demo>
</template>

<script>
//引入Demo组件
import Demo from "./components/Demo.vue";
import { ref } from "vue";

export default {
  name: "App",
  components: { Demo },
  setup() {
    let isShowDemo = ref(true);
    return { isShowDemo };
  },
};
</script>
```

`Demo.vue`文件内容

```vue
<template>
  <div>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click="sum++">点击加1</button>
  </div>
</template>

<script>
//引入生命周期函数
import {
  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
} from "vue";
export default {
  name: "Demo",
  setup() {
    console.log("----setup----");
    //2.通过组合式API的形式使用生命周期函数,
    // 该配置的生命周期函数要先于配置项的形式的生命周期函数
    onBeforeMount(() => {
      console.log("----onBeforeMount----");
    });
    onMounted(() => {
      console.log("----onMounted----");
    });
    onBeforeUpdate(() => {
      console.log("----onBeforeUpdate----");
    });
    onUpdated(() => {
      console.log("----onUpdated----");
    });
    onBeforeUnmount(() => {
      console.log("----onBeforeUnmount----");
    });
    onUnmounted(() => {
      console.log("----onUnmounted----");
    });
    let sum = ref(0);
    //返回一个对象(常用)
    return {
      sum,
    };
  },
  //1.通过配置项的形式使用生命周期函数，是可行的，跟Vue2一样
  beforeCreate() {
    console.log("----beforeCreate----");
  },
  created() {
    console.log("----created----");
  },
  beforeMount() {
    console.log("----beforeMount----");
  },
  mounted() {
    console.log("----mounted----");
  },
  beforeUpdate() {
    console.log("----beforeUpdate----");
  },
  updated() {
    console.log("----updated----");
  },
  //注意这里改名
  beforeUnmount() {
    console.log("----beforeUnmount----");
  },
  unmounted() {
    console.log("----unmounted----");
  },
};
</script>
```

执行效果，**可以同时写组合式和配置式**，但建议只用一种防止流程混乱。

![image-20261114192019382](./assets/image-20261114192019382.png)

### 2.10 自定义hook函数(重要)

`hook`本质是一个函数，把`setup`函数中使用的**Composition API**进行了封装。它类似于Vue2中的`mixin`混入。

自定义`hook`的优势是**代码复用**，让`setup`代码中的逻辑更清晰易懂。

**案例：实现获取鼠标点击坐标的功能**

```vue
<template>
  <div>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click="sum++">点击加1</button>
    <hr />
    <h2>当前点击时鼠标坐标为：x:{{ point.x }},y:{{ point.y }}</h2>
  </div>
</template>

<script>
import { ref, reactive, onMounted, onBeforeUnmount } from "vue";
export default {
  name: "Demo",
  setup() {
    let sum = ref(0);
    let point = reactive({
      x: 0,
      y: 0,
    });

    //获取鼠标坐标的方法
    function savePoint(event) {
      console.log(event.pageX, event.pageY);
      point.x = event.pageX;
      point.y = event.pageY;
    }
    onMounted(() => {
      //window上挂载鼠标点击事件，获取鼠标坐标
      window.addEventListener("click", savePoint);
    });

    onBeforeUnmount(() => {
      //移除绑定的鼠标点击事件
      window.removeEventListener("click", savePoint);
    });
    //返回一个对象(常用)
    return {
      sum,
      point,
    };
  },
};
</script>
```

通过hook优化案例，实现功能在多个vue文件中复用。

hook函数文件编写`usePoint.js`,一般以use开头，并放入`src——hooks`文件夹下

```js
//hook函数文件名一般以use名称开始，并放入hooks文件夹中
//引入需要使用的相关Composition API
import { reactive, onMounted, onBeforeUnmount } from "vue";

//函数名也以use开始最好，也可以写其他的，当然也可不写
export default function () {
  //实现鼠标打点(鼠标坐标)相关的数据
  let point = reactive({
    x: 0,
    y: 0,
  });

  //获取鼠标坐标的方法
  function savePoint(event) {
    // console.log(event.pageX, event.pageY);
    point.x = event.pageX;
    point.y = event.pageY;
  }
  onMounted(() => {
    //window上挂载鼠标点击事件，获取鼠标坐标
    window.addEventListener("click", savePoint);
  });

  onBeforeUnmount(() => {
    //移除绑定的鼠标点击事件
    window.removeEventListener("click", savePoint);
  });

  //一般需要把处理结果返回，方便外部调用时接收
  return point;
}
```

在`Demo.vue`文件中使用`hook`函数

```vue
<template>
  <div>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click="sum++">点击加1</button>
    <hr />
    <h2>当前点击时鼠标坐标为：x:{{ point.x }},y:{{ point.y }}</h2>
  </div>
</template>

<script>
import { ref } from "vue";
//引入自定义hook函数
import usePoint from "../hooks/usePoint";

export default {
  name: "Demo",
  setup() {
    let sum = ref(0);
    //使用hook函数,需要在setup中写
    let point = usePoint();
    //返回一个对象(常用)
    return {
      sum,
      point,
    };
  },
};
</script>
```

### 2.11 toRef与toRefs函数

`toRef`单词翻译的意思就是把不是ref的内容变成`ref`。

**toRef函数**作用是创建一个`ref`对象(实际是`ObjectRefImpl`对象)，其`value`值指向另一个对象中的某个属性值。它与ref函数的区别就是ref函数创建的是一个新`ref`对象，它的内容与源对象无关，而`toRef`创建的对象相当于源对象的一个**引用**，它的内容修改源对象也会修改。

语法:`const name=toRef(person,"name")`。

其主要应用场景是需要将响应式对象中的**某个属性单独提取出来**提供给外部使用时，还不想失去响应式。

```vue
<template>
  <div>
    <h2>person:{{ person }}</h2>
    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ salary }}K</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="salary++">修改薪资</button>
  </div>
</template>

<script>
import { ref, reactive, toRef } from "vue";
export default {
  name: "Demo",
  setup() {
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });
    //三种方式
    const name1 = person.name;
    console.log(name1); //张三

    const name2 = ref(person.name);
    console.log(name2); //RefImpl对象
      
    //toRef对象name3的.value获取的值其实就是源对象`person.name`的数据,类似于一种桥接。
    const name3 = toRef(person, "name");
    console.log(name3); //ObjectRefImpl对象，这里的name3就是person中的name

    //分别取出person对象属性内容，防止在模板中重复使用person.
    //1.错误写法，该写法相当于name=person.name，person.name是普通字符串张三，会让页面数据失去响应式
    // return {
    //   name: person.name,
    //   age: person.age,
    //   salary: person.job.j1.salary,
    // };
    //2.错误写法2，该写法相当于name=ref(person.name),实际是利用普通字符串张三新建了一个ref对象返回，与原本的person对象无关
    // return {
    //   //返回person是为了演示person内容是否变化
    //   person,
    //   name: ref(person.name),
    //   age: ref(person.age),
    //   salary: ref(person.job.j1.salary),
    // };
    //3.正确写法
    return {
      //返回person是为了演示person内容是否变化
      person,
      //toRef第一个参数是对象，第二个参数是对象中的属性名
      name: toRef(person, "name"),
      age: toRef(person, "age"),
      salary: toRef(person.job.j1, "salary"),
    };
  },
};
</script>
```

![image-20261116155943222](./assets/image-20261116155943222.png)

理解写法1为什么不是响应式的原因。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <script>
      let person = {
        name: "张三",
        age: 18,
      };

      let p = new Proxy(person, {
        //体现数据响应式
        set(target, propName, value) {
          console.log(`${propName}被修改了，我要去更新页面`);
          Reflect.set(target, propName, value);
        },
      });

      p.name = "李四"; //是响应式的
      console.log(p.name); //李四
      let name = p.name; //相当于 let name='李四'
      name = "王五"; //修改name变量不会影响p与person，并非响应式

    </script>
  </body>
</html>

```

`toRefs`与`toRef`功能一致，但可以批量创建多个ref对象，语法为`toRefs(person)`。

```vue
<template>
  <div>
    <h2>person:{{ person }}</h2>
    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ job.j1.salary }}K</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="job.j1.salary++">修改薪资</button>
  </div>
</template>

<script>
import { ref, reactive, toRef, toRefs } from "vue";
export default {
  name: "Demo",
  setup() {
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });

    //1.toRef写法
    // return {
    //   //返回person是为了演示person内容是否变化
    //   person,
    //   name: toRef(person, "name"),
    //   age: toRef(person, "age"),
    //   salary: toRef(person.job.j1, "salary"),
    // };
    console.log(toRefs(person)); //{name: ObjectRefImpl, age: ObjectRefImpl, job: ObjectRefImpl}
    //2.toRefs写法,toRefs只能处理对象的第一层属性，深层属性依然要自主读取
    return {
      //返回person是为了演示person内容是否变化
      person,
      //toRefs返回值是个对象，需要展开才能放入返回对象中，
      ...toRefs(person),
    };
  },
};
</script>
```

## 三、其他Composition API函数

### 3.1 shallowReactive与shallowRef

`shallow`单词的含义是浅层、浅薄的意思。

`shallowReactive`只处理对象**最外层属性的响应式**(浅响应式) 。

`shallowRef`只处理**基本数据类型**的响应式，不进行对象的响应式处理。

使用场景为：(核心还是创建响应式数据，只是创建的响应式是浅层的)

+ 如果有一个对象数据，结构比较深，但变化时只是最外层属性变化时，使用`shallowReactive`；
+ 如果有一个对象数据，后续功能不会修改该对象中的属性，而是**使用新的对象来替换**时，使用`shallowRef`；

```vue
<template>
  <div>
    <h4>当前的x值是：{{ x.y }}</h4>
    <!-- 直接修改内部属性无效 -->
    <button @click="x.y++">点击x+1</button>
    <!-- 通过替换对象修改内容有效 -->
    <button @click="x={y:888}">只替换对象修改数据，不直接修改内部数据</button>
    <h2>person:{{ person }}</h2>
    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ job.j1.salary }}K</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="job.j1.salary++">修改薪资</button>
  </div>
</template>

<script>
import { ref, reactive, toRefs, shallowReactive, shallowRef } from "vue";
export default {
  name: "Demo",
  setup() {
    //1. 只考虑第一层数据的响应式时使用
    // let person = shallowReactive({
    //   name: "张三",
    //   age: 18,
    //   job: {
    //     j1: {
    //       salary: 20,
    //     },
    //   },
    // });
    let person = shallowReactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });
    //2. 如果是基本数据类型，ref与shallowRef是一样的。
    // let x = ref(0);
    // let x = shallowRef(0);
    // 如果是对象数据类型，则ref能处理,它会去调用reactive，shallowRef不会去处理,它不会去调用reactive，value值的对象不是proxy对象,
    // let x = ref({ y: 0 });
    let x = shallowRef({ y: 0 });
    console.log(x);

    return {
      //返回person是为了演示person内容是否变化
      person,
      //toRefs返回值是个对象，需要展开才能放入返回对象中，
      ...toRefs(person),
      x,
    };
  },
};
</script>
```

### 3.2 readonly与shallowReadonly

`readonly`是让一个响应式数据变为只读的(深只读)。

`shallowReadonly`是让一个响应式数据变为只读的(浅只读)。

其应用场景为不希望数据被修改时。最常用与**处理外部组件传入的数据**，设置为只读可以防止错误修改。

```vue
<template>
  <div>
    <h4>当前求和为：{{ sum }}</h4>
    <button @click="sum++">点击sum+1</button>

    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ job.j1.salary }}K</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="job.j1.salary++">修改薪资</button>
  </div>
</template>

<script>
import { ref, reactive, toRefs, readonly, shallowReadonly } from "vue";
export default {
  name: "Demo",
  setup() {
    let sum = ref(0);
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });
    //让响应式对象变为只读，无法修改
    //1. 深层只读
    // person = readonly(person);
    //2. 浅层只读，只有第一层属性只读，深层的属性依然可以修改
    person = shallowReadonly(person);

    //让响应式数据变为只读readonly与shallowReadonly效果一样
    sum = readonly(sum);
    // sum = shallowReadonly(sum);
    return {
      ...toRefs(person),
      sum,
    };
  },
};
</script>
```

### 3.3 toRaw与markRaw

`raw`单词有原始，未加工的意思。`toRaw`函数的功能就是把一个由`reactive`生成的**响应式对象**转化为**普通对象**。主要是用于读取响应式对象对应的普通对象，对这个普通对象的所有操作都**不会引起页面更新**，但普通对象的数据还是会被修改。

`reactive`是把普通数据变为响应式数据，`toRaw`是把响应式数据变为普通数据。

```vue
<template>
  <div>
    <h4>当前求和为：{{ sum }}</h4>
    <button @click="sum++">点击sum+1</button>

    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ job.j1.salary }}K</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="job.j1.salary++">修改薪资</button>
    <button @click="showRawPerson">输出最原始的person</button>
  </div>
</template>

<script>
import { ref, reactive, toRefs, toRaw } from "vue";
export default {
  name: "Demo",
  setup() {
    let sum = ref(0);
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });

    function showRawPerson() {
      //注意：toRaw返回的对象p是一个普通对象，person对象不会受影响,修改普通对象的值，person中的内容也会被修改，但页面不会刷新
      const p = toRaw(person);
      p.age++;
      console.log(person); //Proxy(Object) {name: '张三', age: 19, job: {…}} person依然是响应式的，直接修改它的值页面会刷新
      console.log(p); //{name: '张三', age: 19, job: {…}}
      //不能使用在ref生成的响应式数据,使用后依然是原本的响应式数据
      const n = toRaw(sum);
      console.log(n);
      n.value++; //修改n的value值,sum会变，页面也会变
    }
    return {
      ...toRefs(person),
      sum,
      showRawPerson,
    };
  },
};
</script>
```

`markRaw`函数的功能是标记一个对象，使其永远不会再成为响应式对象。其应用场景：

1. 有些值不应被设置为响应式的，例如复杂的第三方类库等，没有响应式渲染效率会提高；
2. 当渲染具有**不可变数据的大列表**时，跳过响应式转换可以提高性能；

> `markRaw`的本质原理就是在对象上添加了一个新属性`__v_skip: true`，有了这个属性就会当普通对象处理,该属性是只读的

```vue
<template>
  <div>
    <h4>当前求和为：{{ sum }}</h4>
    <button @click="sum++">点击sum+1</button>

    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2>薪资：{{ job.j1.salary }}K</h2>
    <h2 v-show="person.car">车子：{{ person.car }}</h2>
    <button @click="name += '@'">修改姓名</button>
    <button @click="age++">修改年龄</button>
    <button @click="job.j1.salary++">修改薪资</button>
    <button @click="showRawPerson">输出最原始的person</button>
    <button @click="addCar">给人添加一台车</button>
    <button @click="person.car.name += '!'">换车名</button>
    <button @click="changePrice">换价格</button>
  </div>
</template>

<script>
import { ref, reactive, toRefs, toRaw, markRaw } from "vue";
export default {
  name: "Demo",
  //setup默认只执行一次
  setup() {
    let sum = ref(0);
    let person = reactive({
      name: "张三",
      age: 18,
      job: {
        j1: {
          salary: 20,
        },
      },
    });

    function showRawPerson() {
      const p = toRaw(person);
      p.age++;
      console.log(person);
      console.log(p);
      const n = toRaw(sum);
      console.log(n);
      n.value++;
    }

    function addCar() {
      let car = { name: "奔驰", price: 40 };
      //直接给person对象新增car属性,给响应式person身上追加的任何属性都是响应式的
      // person.car = car;
      // console.log(person);
      //标记后追加，标记的内容则永远不会成为响应式的，就当原始数据在用
      //markRaw的本质原理就是在car对象上添加了一个新属性__v_skip: true，有了这个属性就会当普通对象处理,该属性是只读的
      person.car = markRaw(car);
      console.log(person);
    }

    function changePrice() {
      person.car.price++;
      //价格数据依然会变化，但页面不会刷新改变
      console.log(person.car.price);
    }
    return {
      sum,
      //把person对象交出去，就是为了后续person新增属性可以读取
      person,
      ...toRefs(person),
      showRawPerson,
      addCar,
      changePrice,
    };
  },
};
</script>
```

### 3.4 customRef

`customRef`是用于创建一个**自定义的Ref**，并对其依赖项的**跟踪track**和**更新触发trigger**进行显式控制。

案例：input输入内容，其相关的内容等一秒后再更新。

```vue
<template>
  <div>
    <input type="text" v-model="keyWrod" />
    <h3>{{ keyWrod }}</h3>
  </div>
</template>

<script>
// 引入customRef函数
import { ref, customRef } from "vue";

export default {
  name: "App",
  setup() {
    //使用vue内置的ref
    // let keyWrod = ref("hello");
    //自定义的ref函数，名为myRef，也可以是其他名称
    function myRef(value, delay) {
      console.log("----myRef-----", value);
      //需要返回customRef函数的返回值
      //customRef的参数是一个函数,这个参数也有两个参数track,trigger
      //trigger是触发器，用于通知vue去重新解析模板
      //track是追踪，用于通知vue去追踪数据，数据就是get方法返回的数据
      //customRef函数必须返回一个对象，否则会报错
      return customRef((track, trigger) => {
        //设置一个变量用于防抖
        let timer;
        return {
          get() {
            //读取myRef生成的数据时，就会触发get
            console.log(`有人从myRef这个容器中读取数据了，我把${value}返回`);
            track(); //追踪value的变化(提前和get商量一下，让它认为返回的value是有用的)
            return value;
          },
          set(newValue) {
            //修改myRef生成的数据时，就会触发set
            console.log(`有人把myRef这个容器中数据该为了，我把${newValue}返回`);
            // 为了防止重复开启定时器，使用timer清除之前开启的定时器
            clearInterval(timer);
            timer = setTimeout(() => {
              //修改value值
              value = newValue;
              trigger(); //重新解析模板
            }, delay);
          },
        };
      });
    }
    let keyWrod = myRef("hello", 1000);
    return { keyWrod };
  },
};
</script>
```

### 3.5 provide和inject

`provide`是提供数据，`inject`是注入数据。它们是一种用于**祖与后代组件间通信方式**。

其使用方式就是父组件有一个`provide`选项来提供数据，子组件有一个`inject`选择来开始使用这些数据。这里的父组件只要提供数据，其所有的后代组件都可以获取数据。

> 父子间通信还是使用之前的`props`最好，祖孙间的通信才使用`provide`和`inject`。

案例：实现祖孙之间传递数据，子组件不获取数据。其中祖组件就是App组件

`App.vue`文件

```vue
<template>
  <div class="app">
    <h3>我是App组件(祖组件):{{ name }}----{{ price }}</h3>
    <Parent />
  </div>
</template>

<script>
//引入provide
import { reactive, toRefs, provide } from "vue";
import Parent from "./components/Parent.vue";
export default {
  name: "App",
  components: { Parent },
  setup() {
    let car = reactive({
      name: "宝马",
      price: "40w",
    });
    //给自己的后代组件传递数据，参数1是传递数据的名称，参数2是具体的数据
    provide("car", car);
    return { ...toRefs(car) };
  },
};
</script>

<style>
.app {
  background-color: gray;
  padding: 10px;
}
</style>
```

`Parent.vue`文件

```vue
<template>
  <div class="parent">
    <h3>我是Parent组件(父组件)</h3>
    <Son />
  </div>
</template>

<script>
import Son from "./Son.vue";
export default {
  name: "Parent",
  components: { Son },
};
</script>

<style>
.parent {
  background-color: skyblue;
  padding: 10px;
}
</style>
```

`Son.vue`文件

```vue
<template>
  <div class="son">
    <h3>我是Son组件(子组件):{{ car.name }}----{{ car.price }}</h3>
    <Child />
  </div>
</template>

<script>
import Child from "./Child.vue";
import { inject } from "vue";
export default {
  name: "Son",
  components: { Child },
  setup() {
    let car = inject("car");
    console.log(car); //car还是响应式的数据 Proxy(Object) {name: '宝马', price: '40w'}
    return { car };
  },
};
</script>

<style>
.son {
  background-color: orange;
  padding: 10px;
}
</style>
```

`Child.vue`文件

```vue
<template>
  <div class="child">
    <h3>我是Child组件(孙组件):{{ car.name }}----{{ car.price }}</h3>
  </div>
</template>

<script>
import { inject } from "vue";
export default {
  name: "Child",
  setup() {
    let car = inject("car");
    console.log(car); //car还是响应式的数据 Proxy(Object) {name: '宝马', price: '40w'}
    return { car };
  },
};
</script>

<style>
.child {
  background-color: yellow;
  padding: 10px;
}
</style>
```

![image-20261118172905515](./assets/image-20261118172905515.png)

### 3.6 响应式数据的判断

要判断数据是否是响应式的，常用的有4个方法：

+ `isRef`：检查一个值是否是一个**ref对象**，是就返回true,不是就返回false;
+ `isReactive`：检查一个对象是否是一个**reactive对象**，是就返回true,不是就返回false;
+ `isReadonly`：检查一个对象是否是一个**readonly对象**，是就返回true,不是就返回false;
+ `isProxy`：检查一个对象是否是由`reactive`或`readonly`方法创建的**代理Proxy对象**，是就返回true,不是就返回false;

```vue
<template>
  <h3>我是App组件</h3>
</template>

<script>
//引入provide
import {
  ref,
  reactive,
  toRefs,
  readonly,
  isReactive,
  isRef,
  isReadonly,
  isProxy,
  toRaw,
} from "vue";
export default {
  name: "App",
  setup() {
    let car = reactive({
      name: "宝马",
      price: "40w",
    });
    let sum = ref(0);
    let car2 = readonly(car);

    console.log(isRef(sum)); //true
    console.log(isReactive(car)); //true
    console.log(isReadonly(car2)); //true
    console.log(isProxy(car)); //true
    //readonly虽然修饰了一个响应式数据，但返回的依然是Proxy对象
    console.log(isProxy(car2)); //true
    console.log(isProxy(sum)); //false
    console.log(isProxy(toRaw(car))); //false

    return { ...toRefs(car) };
  },
};
</script>
```

## 四、Composition API的优势

使用传统的配置式`Options API`，新增或者修改一个需求，就需要分别在`data`、`methods`、`computed`里修改。如果**功能特别多**，配置就特别复杂，修改功能特别复杂，因为**每个功能都被拆散到不同的配置项中**。

![image-20261118175040383](./assets/image-20261118175040383.png)

而使用组合式`Composition API`,可以更加优雅的组织代码、函数，**让相关功能的代码更有序的组织在一起**。一个功能相关的内容都放在一起，如果把每个功能的内容都变为一个`hook`函数,这样功能的复用就更简单，修改也很简单。

![image-20261118175249911](./assets/image-20261118175249911.png)

## 五、Vue3新的组件

这些组件都是Vue3内部已经写好的组件，直接在模板中使用即可。

### 5.1 Fragment

在vue2中，组件模板中必须**有且只有一个**根标签。而vue3中，组件模板可以没有根标签，其原因就是vue3内部会将多个标签包含在一个`Fragment`虚拟元素中,最后是**不会渲染到页面上**的。它的效果类似于`template`标签，也是只起到包裹结构不会渲染到页面上。

`Fragment`的好处就是**减少标签层级**，减小内存的占用。

```vue
<template>
  <!-- 因为有fragment标签，默认是vue3自动写，这里才可以同时写三个根标签 -->
  <h3>我是App组件</h3>
  <h3>我是App组件</h3>
  <h3>我是App组件</h3>
</template>

<script>
//引入provide
import { reactive, toRefs } from "vue";
export default {
  name: "App",
  setup() {
    let car = reactive({
      name: "宝马",
      price: "40w",
    });

    return { ...toRefs(car) };
  },
};
</script>
```

![image-20261119144058401](./assets/image-20261119144058401.png)

### 5.2 Teleport

`Teleport`是一种能够将我们的**组件html结构**移动到指定位置的技术。

```html
<teleport to="传送位置">
    <!--传送的内容-->
    <div class="dialog" v-if="isShow">
      <h3>一个弹窗</h3>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <button @click="isShow = false">关闭弹窗</button>
    </div>
</teleport>
```

案例：实现一个弹窗功能，弹窗是一个单独的组件`Dialog.vue`，作为`Child.vue`组件的子组件展示。

`App.vue`文件

```vue
<template>
  <div class="app">
    <h3>我是App组件(父组件)</h3>
    <Son />
  </div>
</template>

<script>
import Son from "./components/Son.vue";
export default {
  name: "App",
  components: { Son },
};
</script>

<style>
.app {
  background-color: gray;
  padding: 10px;
}
</style>
```

`Son.vue`文件

```vue
<template>
  <div class="son">
    <h3>我是Son组件(子组件)</h3>
    <Child />
  </div>
</template>

<script>
import Child from "./Child.vue";
export default {
  name: "Son",
  components: { Child },
};
</script>

<style>
.son {
  background-color: orange;
  padding: 10px;
}
</style>
```

`Child.vue`文件

```vue
<template>
  <div class="child">
    <h3>我是Child组件(孙组件)</h3>
    <Dialog />
  </div>
</template>

<script>
import Dialog from "./Dialog.vue";
export default {
  name: "Child",
  components: { Dialog },
};
</script>

<style>
.child {
  background-color: yellow;
  padding: 10px;
}
</style>
```

`Dialog.vue`文件

```vue
<template>
  <div>
    <button @click="isShow = true">点击弹窗</button>
    <div class="dialog" v-if="isShow">
      <h3>一个弹窗</h3>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <button @click="isShow = false">关闭弹窗</button>
    </div>
  </div>
</template>

<script>
import { ref } from "vue";
export default {
  name: "Dialog",
  setup() {
    let isShow = ref(false);
    return { isShow };
  },
};
</script>

<style>
.dialog {
  width: 300px;
  height: 300px;
  background-color: pink;
}
</style>
```

实现效果

![image-20261119154336804](./assets/image-20261119154336804.png)



解决上述问题，使用`teleport`将内容传送到body中，修改`Dialog.vue`文件

```vue
<template>
  <div>
    <button @click="isShow = true">点击弹窗</button>
    <!-- 使用teleport,to属性可指定要传送的位置，可以是html元素也可以是css选择器，写法跟css中是一样的-->
    <teleport to="body">
      <!-- 外部添加一个遮罩层 -->
      <div class="mask" v-if="isShow">
        <div class="dialog">
          <h3>一个弹窗</h3>
          <h4>一些内容</h4>
          <h4>一些内容</h4>
          <h4>一些内容</h4>
          <button @click="isShow = false">关闭弹窗</button>
        </div>
      </div>
    </teleport>
  </div>
</template>

<script>
import { ref } from "vue";
export default {
  name: "Dialog",
  setup() {
    let isShow = ref(false);
    return { isShow };
  },
};
</script>

<style>
.dialog {
  position: absolute;
  top: 50%;
  left: 50%;
  /* 参考自身移动一半位置 */
  transform: translate(-50%, -50%);
  text-align: center;
  width: 300px;
  height: 300px;
  background-color: pink;
}
.mask {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  background-color: rgba(0, 0, 0, 0.5);
}
</style>
```

运行效果

![image-20261119175626779](./assets/image-20261119175626779.png)

当然，不添加到body中，还可以在`index.html`中创建一个**有id的div**。

```html
<!DOCTYPE html>
<html lang="">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title><%= htmlWebpackPlugin.options.title %></title>
  </head>
  <body>
    <noscript>
      <strong>We're sorry but <%= htmlWebpackPlugin.options.title %> doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
    <div id="mm"></div>
  </body>
</html>

```

然后就可以使用`id`进行传送

```html
<teleport to="#mm">
  <!-- 外部添加一个遮罩层 -->
  <div class="mask" v-if="isShow">
    <div class="dialog">
      <h3>一个弹窗</h3>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <h4>一些内容</h4>
      <button @click="isShow = false">关闭弹窗</button>
    </div>
  </div>
</teleport>
```

> [!NOTE]
>
> 该案例中还可以看到一个内容，就是使用`v-if`修饰的内容，没有内容时它所在的位置会有一个`v-if`的注释，有内容时就会使用内容替换`v-if`的注释。该现象也说明了vue实现`v-if`的原理，就是使用注释占位。

### 5.3 Suspense

`Supense`组件的作用就是等待**异步组件**加载时，可先渲染一些额外内容展示，让应用有更好的用户体验。本质上就是一个使用两个**具名插槽的组件**，这两个插槽的名称为`default`与`fallback`。

所谓**异步组件**，就是**动态引入**的组件，而普通方式引入组件叫**静态引入**。其写法如下:

```js
//2.异步(动态)引入组件 借助函数defineAsyncComponent
import { defineAsyncComponent } from "vue";
//defineAsyncComponent函数的参数是一个函数，其返回值就是引入的组件
//这里是箭头函数简写，使用import函数引入组件文件，import函数的参数就是文件路径
const Son = defineAsyncComponent(() => import("./components/Son.vue"));
```

以一个父组件`App.vue`一个子组件`Son.vue`为例，静态引入与动态引入在**低网速时**的区别就是:

1. **静态引入**时，父组件`App.vue`与子组件`Son.vue`内容是同时加载出来的；
2. **动态引入**时，父组件`App.vue`内容会先加载出来，然后等一会儿后，子组件`Son.vue`内容是才加载出来。

产生上述情况的原因是两种方式解析流程不同，静态引入是`App.vue`组件渲染必须等到`Son.vue`组件引入成功后才渲染，因此是同时出现。静态引入的问题就是如果**嵌套引入层次很深**，则需要等待最里层的渲染成功才能一步步成功。

动态引入则是`App.vue`组件可以先渲染部分内容不用等待`Son.vue`，`Son.vue`组件内容加载完成后再渲染到App.vue上。异步引入虽然没有静态引入的问题，但还是有个问题，开始会让用户以为`Son.vue`的内容丢失了,然后等待一段时间`Son.vue`内容闪现出来有页面抖动。

内容闪现的问题就可以使用`Supense`组件解决，目前vue3中`Supense`还在实验阶段，控制台会弹出提示。

`Supense`组件使用步骤：

1. 异步引入组件；
2. 使用`Suspense`包裹组件，并配置好`default`与`fallback`内容。

案例：使用`Suspense`实现组件内容延迟加载

`App.vue`文件

```vue
<template>
  <div class="app">
    <h3>我是App组件(父组件)</h3>
    <Son />
    <!-- Suspense是使用插槽实现的 -->
    <Suspense>
      <template v-slot:default>
        <Son />
      </template>
      <!-- default内容没有时就展示fallback的内容 -->
      <template v-slot:fallback>
        <h3>内容加载中。。。</h3>
      </template>
    </Suspense>
  </div>
</template>

<script>
// 1.同步(静态)引入组件
// import Son from "./components/Son.vue";

//2.异步(动态)引入组件 借助函数defineAsyncComponent
import { defineAsyncComponent } from "vue";
//defineAsyncComponent函数的参数是一个函数，其返回值就是引入的组件
//这里是箭头函数简写，使用import函数引入组件文件，import函数的参数就是文件路径
const Son = defineAsyncComponent(() => import("./components/Son.vue"));

export default {
  name: "App",
  components: { Son },
};
</script>

<style>
.app {
  background-color: gray;
  padding: 10px;
}
</style>
```

`Son.vue`文件

```vue
<template>
  <div class="son">
    <h3>我是Son组件(子组件)</h3>
    {{ sum }}
  </div>
</template>

<script>
import { ref } from "vue";
export default {
  name: "Son",
  //   setup() {
  //     let sum = ref(0);
  //     //1.返回普通对象
  //     // return {sum};
  //     //2.返回Promise对象，实现内容延时返回。则必须使用Suspense组件解析才行，不使用组件内容则会丢失
  //     return new Promise((resolve, reject) => {
  //       //延时1秒返回对象
  //       setTimeout(() => {
  //         resolve({ sum });
  //       }, 1000);
  //     });
  //   },
  //3.异步setup也是必须使用Suspense组件解析才行，不使用组件内容则会丢失
  async setup() {
    let sum = ref(0);
    let p = new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve({ sum });
      }, 1000);
    });
    return await p;
  },
};
</script>

<style>
.son {
  background-color: orange;
  padding: 10px;
}
</style>
```

运行效果

![image-20261119190957431](./assets/image-20261119190957431.png)

## 六、其他变化

### 6.1 全局API的转移

在vue2中有许多全局API和全局配置，例如：注册全局组件，注册全局指令等。

```js
//注册全局组件
Vue.component('MyButton',{
    data:()=>({
        count:0
    }),
    template:'<button @click="count++">Clicked{{ count }} times.</button>'
})

//注册全局指令
Vue.directive('focus',{
    inserted:el => el.focus()
})
```

它们都需要使用`Vue`这个构造函数对象，而Vue3已经移除的该对象。

Vue3中就对这些API做出了调整：将全局的API,即`Vue.xxx`调整到**应用实例**`app`上,其内容对比如下：

| Vue2全局API                | Vue3实例API                          |
| -------------------------- | ------------------------------------ |
| `Vue.config.xxxx`          | `app.config.xxxx`                    |
| `Vue.config.productionTip` | 已移除(Vue3更智能，可根据情况发警告) |
| `Vue.component`            | `app.component`                      |
| `Vue.directive`            | `app.directive`                      |
| `Vue.mixin`                | `app.mixin`                          |
| `Vue.use`                  | `app.use`                            |
| `Vue.prototype`            | `app.config.globalProperties`        |

### 6.2 Vue3中小改变

1.data选项需要始终被声明为一个函数，不能再是对象。

2.动画过渡类名的更改：

+ Vue2写法

  ```js
  .v-enter,
  .v-leave-to {
    opacity:0;
  }
  .v-leave,
  .v-leave-to {
    opacity:1;
  }
  ```

+ Vue3写法,添加了一个`from`语义化更明确,与to形成对比

  ```js
  .v-enter-from,
  .v-leave-to {
    opacity:0;
  }
  .v-leave-from,
  .v-leave-to {
    opacity:1;
  }
  ```

3.移除了`keyCode`作为`v-on`的修饰符,也就是不能再写`v-on:keyup.13`，可以写`v-on:keyup.enter`，同时也不再支持`config.keyCodes`根据键值给按键**取别名**，这种也是使用了`keyCode`，移除的原因就是`keyCode`的兼容性比较差。

4.移除v-on的`.native`修饰符,也就是将原生的`click`当作自定义事件处理，Vue3采用的新的写法,使用`emits`进行声明

+ 父组件中绑定事件

  ```js
  <my-component 
    v-on:close='handleComponentEvent'
    v-on:click='handleNativeEvent'
  />
  ```

+ 子组件中声明自定义事件

  ```js
  <script>
   export default {
     emits:['close']
  }
  </script>
  ```

5.移除过滤器(`filter`),也就是`|`,vue2中使用过滤器虽然很方便，但它需要一个自定义语法，打破了`{{}}`中的表达式是`只是JavaScript`的假设，这不仅仅有学习成本，而且还有实现成本！

Vue3就建议用方法调用或计算属性去替换过滤器。

### 6.3 其他新的变化

建议去学习**Vue3官方文档**，对比Vue2的内容去学习。或练习成型项目去学习相关新的知识点。
