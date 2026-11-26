# fire-and-forget

- fire-and-forget（发射后不管 / 即发即弃） 是计算机领域比较常见、很经典的一个术语，尤其在异步编程、网络通信、消息队列和分布式系统中经常出现



# 当代码重复，但不同点依靠是大于小于符号不同时

### 寻求有没有第三方，因为这大于和小于本质比较的是两者

### 找到第三方则

```ts
        let bolnVal =  this.isMax ? this.data[i] < this.data[i2] : this.data[i] > this.data[i2]
```

- this.isMax就是第三方



# redis之后开发需要再用，因为现在用你服务器的人又不多





# 流式传输

这段代码使用的是 **SSE（Server-Sent Events，服务器推送事件）**，核心链路是：

```
浏览器 fetchEventSource
        ↓ POST 请求
Express res.write()
        ↓
data: {...}\n\n
        ↓
前端 onmessage()
```

## 1. `fetchEventSource` 是什么？

它来自微软的库：

```
@microsoft/fetch-event-source
```

它是对浏览器 `fetch` 的增强版，用来接收 SSE 数据。

服务端发送：

```
res.write(`data: ${JSON.stringify(data)}\n\n`)
```

前端就会收到：

```
onmessage(msg) {
  console.log(msg.data)
}
```

这里的 `\n\n` 很重要，它表示一条 SSE 消息结束。

------

## 2. 为什么不用原生 `EventSource`？

浏览器原生也支持 SSE：

```
const source = new EventSource('/chat/send')

source.onmessage = event => {
  console.log(event.data)
}
```

但是原生 `EventSource` 有几个限制：

- 只能使用 `GET`
- 不能方便地设置 `POST` 请求体
- 不能自定义 `Authorization` 请求头
- 不能直接发送：

```
{
  cid,
  message
}
```

你的接口需要：

```
POST /chat/send
Authorization: ...
body: JSON.stringify(data)
```

所以使用 `fetchEventSource` 更合适。

它解决的主要问题是：

> 用 `fetch` 的能力发送请求，同时自动按照 SSE 格式解析服务器流

##  你需要记住什么？

不需要记住所有库的 API。AI 开发中更应该记住这几个概念：

### 第一，什么是流式响应

服务端不是一次性返回完整结果，而是边生成边发送。

### 第二，SSE 的基本格式

```
data: 内容\n\n
```

### 第三，`res.write()` 可以持续发送数据

```
res.write('一部分内容')
res.write('另一部分内容')
res.end()
```

### 第四，前端需要读取响应流

可以使用：

- `EventSource`
- `fetchEventSource`
- `fetch + ReadableStream`

