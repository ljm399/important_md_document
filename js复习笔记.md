

# 代码看完，你自己再复述一下，别丢给未来的自己





# 注意有些 if(!adjlist) continue  if判断这些只是为了跳过编译报错的原因，所以之后读代码遇到直接跳过就行，不重要



# 为什么vue对数组使用展开运算符更好，而不是push

`push()` 会直接修改原数组；

展开运算符会创建一个新数组；

Vue 在更新组件时，更容易检测到“引用发生了变化”，从而触发子组件重新渲染。

# 解释for await

`for await...of` 是 JavaScript 中用来**按顺序遍历异步可迭代对象（以及同步可迭代对象）**的循环语句

核心作用

- **等待异步数据**：每次循环时，它会自动等待（`await`）当前 Promise 对象的解析（resolve），然后再进入下一次迭代。
- **顺序执行**：它能保证多个异步操作严格按照**先后顺序**一个接一个地执行，而不是同时并发执行。 [[1](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of)]

基本语法

它只能在标记为 `async` 的函数内部或者模块（module）的最外层使用： 

javascript

```
async function processData(asyncIterable) {
  for await (const item of asyncIterable) {
    console.log(item); // 每次都会等待上一个异步操作完成
  }
}
```

与普通 `for...of` 的区别

- **`for...of`**：只能遍历普通的同步集合。如果直接放一堆 Promise 进去，循环本身不会暂停，它会瞬间把所有 Promise 打印或提交，无法做到“等前一个异步结果出来再跑下一个循环”。
- **`for await...of`**：专为异步迭代器设计，它在底层会暂停整个循环，直到当前的 Promise 变成 `fulfilled` 状态拿到数据

# 一般用i作为外部循环，内部用j

# break，continue，return

- break和return都是结束整个循环
- continue只结束当前循环



# 判断是否超出 32 位有符号整数范围

```
if (result < -(2 ** 31) || result > 2 ** 31 - 1)
```

- 解释

  可以先用 **8 位整数**理解，32 位只是把位数扩大了。

  一个 8 位二进制数有 8 个位置：

  ```
  00000000
  ```

  有符号整数需要区分正数和负数，因此最高位用于表示符号：但最高位也参与运算

  ```
  0xxxxxxx  // 非负数
  1xxxxxxx  // 负数
  ```

  所以非负数最多只有 7 位可用：

  ```
  01111111
  ```

  

  

# 在 JavaScript / Java / C++ 等编程语言中，如果 `if` 语句后面**只有一行代码**，你可以**不写 `{}`**。



# 不要用name充当变量名

- 理由：typeof name，name本来是数组但变为了string

- `name` 在浏览器环境里容易和 `window.name` 冲突
- 不是数组变成了字符串
- 是你用了特殊变量名 `name`

建议别用 `name` 当全局变量名，用 `arr`、`list`、`names` 之类更安全。



# 匿名函数不能单独存在

- 可以变为立刻执行函数

  - ```
    // 1. 括号（最标准、最推荐的IIFE写法）
    (function(){ alert(1) })()
    
    // 2. 负号 -
    -function(){ alert(2) }()
    
    // 3. 逻辑非 !
    !function(){ alert(3) }()
    
    // 4. ~ 按位取反
    ~function(){ alert(4) }()
    
    // 5. void 关键字（无返回值）
    void function(){ alert(5) }()
    
    // 6. + 
    +function(){
      alert('nnn')
    }()
    ```

  - 

- 或者作为变量名赋值





# [] 和 点 寻找属性

第一步：解析  obj[caomai] 

JS 引擎看到方括号，会执行：

1. 先计算括号内部表达式： caomai 

2. 查找作用域链（全局、局部），寻找变量绑定：

- 找到变量 → 取出变量的值，作为属性名

- 没找到变量 → 直接抛出 ReferenceError 引用错误，代码终止，不会往下执行

引擎在这一步就已经报错了，根本不会进入对象内部去查找属性，连对象都还没访问到。

第二步：对比点语法  obj.caomai 

 obj.caomai  的执行逻辑完全不同：

1. 引擎直接把  caomai  当作字面属性名，不会去查找任何变量

2. 直接访问对象  obj ，查找键为  "caomai"  的属性

所以它和变量有没有定义完全无关



# for of 和 for in

（1）你现在的  for...of 

- 遍历的是集合里的属性节点本身，拿到的就是一个个  Attr  对象；

- 只遍历自身包含的属性，不会遍历原型上的东西，干净安全。

  ```
  for(let num of [3,4,6,7]) {
      console.log(num); // 3,4,6,7
  } 
  ```

  

（2） for...in  遍历

 for...in  的规则是：

遍历对象自身属性 + 原型链上所有可枚举属性。

 NamedNodeMap  原型上自带很多方法、属性（比如  getNamedItem 、 item 、 length  等），用  for...in  会把这些原型上的东西也一起遍历出来，输出一大堆没用的键值，污染你的结果。



for...in 的适用场景 & 禁忌场景

一、适合用 for...in 的场景

1. 遍历普通纯对象的键（key），且需要拿到自身+原型可枚举属性

比如你自己写的配置对象、业务数据对象，想遍历所有自定义键：

js

const obj = { a: 1, b: 2 }
for (const key in obj) {
  console.log(key, obj[key])
}


如果只想拿对象自身属性，搭配  hasOwnProperty  过滤原型：

js

for (const key in obj) {
  if (obj.hasOwnProperty(key)) {
    console.log(key)
  }
}


2. 遍历原型上自定义的可枚举属性

当你手动给原型添加了业务属性，需要一并读取时，for...in 天生就会遍历整条原型链。

3. 简单遍历旧环境下的对象键（ES5 时代）

在没有  Object.keys() 、 Object.entries()  之前，for...in 是遍历对象键的主流方式。

二、绝对不要用 for...in 的场景（重点避坑）

1. 遍历数组
数组也是对象，for...in 会遍历数组索引，还可能遍历原型上的属性，顺序混乱、还会拿到多余属性，数组一律用  for 、 forEach 、 for...of 。
2. 遍历 DOM 集合
比如  NodeList 、 HTMLCollection 、 NamedNodeMap（attributes） ，原型上自带大量内置方法，for...in 会把浏览器原生方法全部遍历出来，结果杂乱无用，这类一律用  for...of 。
3. 遍历内置原生对象（Math、Date、DOM元素对象）
原生对象原型自带大量属性，for...in 会遍历出一堆无关内容。

三、现代JS更推荐的替代方案

需求 推荐写法 对比for...in 
获取对象自身所有键  Object.keys(obj)  自动过滤原型，返回数组，可直接用数组方法 
获取键值对  Object.entries(obj)  直接拿到[key,value]，不用手动取值 
遍历可迭代集合（节点、数组）  for...of  只遍历自身迭代项，不碰原型，安全干净 

四、一句话总结

- for...in 专门用来遍历普通对象的键名，尤其适合需要兼顾原型属性的场景；
- 只要是数组、DOM节点集合，一律不用它；
- 日常开发优先用  Object.keys  /  for...of ，for...in 只在特殊读取原型属性时才用。



### foreach 和 for比较

#### foreach特点

特点：

- 写法较紧凑

- 不能用 `break` 结束整个遍历

- 不能用 `continue`，只能用 `return` 跳过当前回调

  - return不会结束整个函数，只结束foreach里面那个箭头函数

- 不适合需要逐个 `await` 的异步遍历

  

### for

可以使用 `break`

可以使用 `continue`

可以配合 `await`

复杂逻辑通常更清晰



# ts语法问题

const a = this.edges.get(vertex)

#### 当a可能为空，导致后面使用出现报错，三种解决办法

1. const a = this.edges.get(vertex)!
2. if(!a) return或者continue
3. a && 对a的使用代码



# 获取宽高的api

## 一、getComputedStyle (DOM)

```js
const boxStyle = getComputedStyle(bxoEl)
boxStyle.width / boxStyle.height
```

1. 拿到 **CSS 最终渲染后的样式字符串**（带单位 `px`，例如 `"45px"`）；
2. `.width` / `.height` 只等于 **content 内容宽高**，不含 padding、border、滚动条；
3. 缺点：拿到的值是字符串，需要 `parseFloat` 转数字才能运算；只能拿到写在样式里的宽高，不会自动包含滚动、边框。

### 1. clientWidth / clientHeight

- 计算公式：`content宽高 + 左右padding`
- 不含 border、不含滚动条宽度、不含 margin；
- 和你 **`getComputedStyle` 取出的 width 本质内容区域一致，只是 `clientWidth` 是纯数字无单位，更适合计算**

## 二、window 页面滚动专属

```js
window.scrollY  // 页面垂直滚动距离，等同于旧版 document.documentElement.scrollTop
window.scrollX  // 页面水平滚动距离
```

### 一张对照表快速区分

| 属性        | 包含 content  | padding | border | margin | 滚动条 | 作用             |
| :---------- | :------------ | :------ | :----- | :----- | :----- | :--------------- |
| clientWidth | ✅             | ✅       | ❌      | ❌      | ❌      | 可视内容区域大小 |
| offsetWidth | ✅             | ✅       | ✅      | ❌      | ❌      | 盒子实际占位大小 |
| scrollWidth | ✅（完整内容） | ✅       | ❌      | ❌      | ❌      | 全部内容总宽度   |

### 补充你代码里两处错误原因

`bxoEl.scrollY` → undefined

只有 window 才有 scrollY，普通 DOM 元素只有 scrollTop；

`window.scrollTop` → undefined

标准浏览器 window 不支持 scrollTop，统一用 `window.scrollY`

### 常见使用场景

只想拿到内容可视宽高：`clientWidth`

获取盒子整体占地多大（包含边框）：`offsetWidth`

判断是否滚动到底部：`el.scrollTop + el.clientHeight === el.scrollHeight`

获取元素在页面上的坐标：配合 offsetTop + 递归查找定位父级

页面滚动监听：`window.scrollY`

getComputedStyle：需要读取具体 css 样式值（颜色、字体、百分比宽度）时使用。

## 三。event.screenX/Y,event.clientX/Y,eventoffsetX/Y

- screen是相对屏幕的，要是浏览器是全屏screenY包括浏览器的工具栏

- client是相对浏览器的空白区域

- offset相对元素

  - .box>.client
    - client就是相对box

  







# getBoundingClinetRect

console.log(div.getBoundingClientRect())//有四个属性，分别是：top, right(108), bottom(108), left
      //x,y是相对于视口左上角的位置(8,8)





# 捕获和冒泡和onclick

### 阶段 1：捕获（从外层向内穿透：body → box → span）

```
body发生了点击，捕获
box发生了点击，捕获
span发生了点击，捕获
```

### 阶段 2：目标阶段（真正点击的元素 span）

DOM0 绑定的 `span.onclick`、addEventListener 冒泡回调，全都在此执行。

```
span发生了点击，onclick
span发生了点击，冒泡
```

### 阶段 3：冒泡（从内向外回溯：span → box → body）

依次执行父级 DOM0 onclick、父级冒泡 listener

```
box发生了点击，onclick
box发生了点击，冒泡
body发生了点击，onclcik
body发生了点击，冒泡
```





# event.target 和 event.currentTarget

`event.target`、`event.currentTarget` 获取到的**都是 DOM 元素对象（Element 节点）**，属于节点里的「元素节点」，并非文本节点、注释节点等其他节点。

### event.target

**真正被点击触发事件的源头元素（事件起源节点）**

- 点击红色 span：`target === span`
- 点击绿色 div 空白区域：`target === div.box`
- 点击页面空白处：`target === body`

### event.currentTarget

**绑定当前事件的那个元素**，固定不变。





# this,currentTarget，target

`target`：事件起源，**不变**；

- `event.target` 永远等于**你鼠标真正点击到的那个原始元素**

`currentTarget / this`：当前正在执行事件监听的元素，跟着冒泡层级变化。





# 默认导出入 和 具名导出入

我看过你本地文件了，当前主要有两个问题。

第一，`02_实现栈结构_链表.ts` 里写的是：

```
import { stack } from "./03_栈结构接口.ts";
```

但 `03_栈结构接口.ts` 里实际导出的是：

```
export default stack
```

这两种写法不匹配：

- `import { stack } ...` 是导入“具名导入”
- `export default stack` 是“默认导出”

所以这里应该二选一：

```
import stack from "./03_栈结构接口.ts";
```

或者把接口文件改成：

```
export interface stack<T> {
  ...
}
```

然后这里写：

```
import type { stack } from "./03_栈结构接口.ts";
```

第二，这个 `stack` 是 **interface**，只在类型层存在，运行到 Node 时不会真的生成 JS 值。
所以更规范的写法应该是 **类型导入**：

```
import type Stack from "./03_栈结构接口.ts";
```

或者如果你改成具名导出：

```
import type { stack } from "./03_栈结构接口.ts";
```

否则你虽然是想“拿类型”，但 Node 会按“运行时模块”去处理导入，容易继续出问题。



# import type

## 一、先结论：什么时候必须 / 推荐用 `import type`

## 1. 只能用 `import type` 的东西（**仅类型，运行时不存在**）

这些代码编译后会被 TS 完全抹除，不存在 JS 运行时代码，必须类型导入：

1. `interface` 接口
2. `type` 类型别名
3. `type enum` 纯类型枚举（`enum` 普通枚举会生成运行时代码，不能只用 `import type`）
4. 类型参数、泛型约束
5. 模块内仅导出的类型声明

```ts
// 类型导出，无运行代码
export interface User { name: string }
export type Status = 0 | 1

// 导入必须 import type
import type { User, Status } from './types'
```

## 2. 推荐用 `import type` 的场景（减少打包体积、规避副作用）

### （1）泛型位置引用类型

只用来做类型约束，不会实例化：

```ts
import type { User } from './types'
function create<T extends User>(data: T) {}
```

### （2）类型断言、类型注解、as 断言

```ts
const info = {} as User
let u: User
```

### （3）解构只拿类型

```ts
import type { User } from './types'
type U = User['name']
```

## 3. 不能只用 `import type`（存在运行时 JS 代码）

这些编译后有真实 JS，普通 `import`，不能加 `type`：

- 普通 `enum` 枚举
- class 类（会生成构造函数）
- 变量、常量、函数
- React/Vue 组件、实例对象

```ts
export enum Color { Red } // 有运行代码
import { Color } from './enum' // 不能 import type
```

## 二、配套：导出时的 `type export`

对应导入规则，导出类型时也可以加 `type`：

```ts
// 写法1
export type User = { name: string }
// 写法2
export { type User } from './user'
```

### 问题：interface 也没有type，但也是import type呀

- `interface` **本身定义语句不需要写 `type`**，但是**导入 / 导出的时候，可以配合 `import type / export type`**

-  不管你导出的是 `type 别名` 还是 `interface`，**导入时**都可以加修饰符：

  ```ts
  // user.ts
  export interface User { name: string }
  export type Admin = { id: number }
  // 导入 interface，使用 import type ✅
  import type { User } from './user'
  
  // 导入 type 别名，使用 import type ✅
  import type { Admin } from './user'
  ```

  **导出同理**：

  ```ts
  // 重导出 interface，加 type 修饰
  export { type User } from './user'
  // 重导出 type 别名，加 type 修饰
  export { type Admin } from './user'
  ```

## 三、额外补充规则（工程化必备，配合 Vite / Webpack /esbuild）

1. **隔离类型与运行代码**

   `import type` 的导入语句在打包阶段直接删除，不会产生导入语句、不会触发模块副作用，打包更小。

2. `import` 混合导入（类型 + 值）

   同一导入既有类型又有运行值，写法：

```ts
import { createUser, type User } from './user'
```

1. 边界区分对照表

   | 内容                | 导入方式      | 运行时是否存在 |
| :------------------ | :------------ | :------------- |
   | interface / type    | `import type` | ❌ 不存在       |
| class / 函数 / 变量 | 普通 `import` | ✅ 存在         |
   | `type enum`         | `import type` | ❌ 不存在       |
| 普通 enum           | 普通 `import` | ✅ 存在         |

## 四、ESLint 强制规则（项目规范化）

开启规则强制类型只用 `import type`：

```
{
  "rules": {
    "import/type-style": ["error", "type-imports"],
    "@typescript-eslint/no-import-type-side-effects": "error"
  }
}
```

## 五、容易踩坑的例子

## 错误

```ts
import { User } from './type'
const user: User = { name: 'xxx' }
// User 只是类型，普通 import 依然会被打包，多余引入
```

## 正确

```ts
import type { User } from './type'
const user: User = { name: 'xxx' }
```

## 特殊：class 不能 type import

```ts
class Person {}
import type { Person } from './cls' // 错误，Person 是运行时类
import { Person } from './cls'     // 正确
```

## 六、总结哪些东西需要 `import type`

1. `interface` 接口
2. `type` 类型别名
3. `type enum` 纯类型枚举
4. 所有仅用于**类型注解、泛型约束、类型推导、as 断言**、不会在运行时调用实例的类型。

需要我给你一份可直接放进项目的 `.eslintrc` 配置，自动强制区分普通导入和类型导入吗？



## 费曼







# while和for使用技巧

### 当你知道循环几次，用for

### 知道循环在什么条件结束，就用while





# 函数的参数定义了个变量，则这个变量名不能再函数体里面使用let/const

`put` 的参数里已经定义了 `index`：

```
put(val: string, index: number)
```

函数体内又用 `let` 定义同名变量：

```
let index = this.hashFunction(val, val.length)
```

它们处于同一函数作用域，所以 TypeScript 报“重复定义”。



# find 和 foreach的理解

### find

`bucket.find(...)` 返回的是找到的整个元素 `item`，类型为 `[string, T] | undefined`，不是元素里的 `value`。所以目前的 `return result` 与声明的 `T | undefined` 不匹配。

此外，`find` 的回调应返回“是否匹配”的布尔值。你返回 `tuplevalue` 会有逻辑错误：当 value 是 `0`、`false` 或空字符串时，会被当成未匹配

- 正确写法

  ```ts
  const result = bucket.find(item => item[0] === key)
  ```



### forEach 无法提前结束遍历，也不会返回匹配项，



# result?.[1]  等价于

```ts
if (result === undefined) {
    return undefined
}
return result[1]
```





# return count === 1?true:false

### return xx?value ?? null





# 类里面console.log()什么时候执行呢





# 记住你能完成一段算法的武器大概率是  “ 递归 “



# 类里面要是方法前面有get，则调用该方法，不用加括号





# `return true` 结束的是整个函数，不只是 `while` 循环。

### 如果只想结束 `while`，应使用 `break`





# 使用a && a.x ，则读出来是 "先判断有没有a，有a则调用a的x"





#       radius[i] = radius[i]++是错误写法，正确写法直接radius[i]++

```js
let x = 5
x = x++

执行过程可以理解成：
x++  // 先得到旧值 5，同时 x 变成 6 
x = 5 // 又把旧值 5 赋回去
```



## 和x+=1 的区别

**`x += 1`**：先将 `x` 加 1，然后返回 `x` 加 1 后的**新值**。

**`x++`（后置自增）**：先返回 `x` 的**原始旧值**供当前表达式使用，然后再把 `x` 加 1

```js
// 1. 使用 x += 1
let a = x += 1; 
// 结果：x 变成 6，a 的值也是 6

// 2. 使用 x++
let b = x++; 
// 结果：x 变成 6，但 b 的值是 5（使用的是加 1 之前的旧值）
```





#     let index = i,leftIndex,rightIndex,largerIndex等同于

```
let index = i
let leftIndex
let rightIndex
let largerIndex
```

