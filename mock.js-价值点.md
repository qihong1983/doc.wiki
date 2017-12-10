# mock.js 价值点
> 降低工作量，提高效率，降低出错率

> RAP 等一些平台也是基于Mock.js二次封装的


## 下载 按装 使用

- npm install mockjs
- import Mock from 'mockjs';

## mock.js与传统.json对比

| .json | mock.js|
| :--   | :---- |
| 一个页面多个接口.json数太多，难以维护   |  一个页面多个接口，一个文件就可以 |
| 不能够动态生成对应value，value都是死的 | 可以随机生成value可以，多次调用随机生成 |
| 联调需要将.json文件手动换成.do或.php等，或进行配置 | 无需替换，无需配置，测试和线上什么接口地址就什么接口地址 |
| 接口文档响影回来的数据篇幅太长 | 篇幅很短，更易于维护 |
|只能同步上线| 前端可以先行上线或后端先行上线 |

## 弊端

- 有的时候无法监控到发的情况地址
- 无法查看到请求参数和响影内容
- es7-fetch 未测

## .json型式

```json
{
   "status": true,
   "msg":"success"
   "data": [{
     "name" : "xiaohong",
     "age" : 28,
     "price": 300
   },{
     "name": "chenjing",
     "age": 28,
     "price": 2000
   }]
}

```

## mock.js 型式

> 模拟真实异步请求地址

> 查看demo ---> http://mockdemo.youyong.ba

``` json
Mock.mock("/a/api/data/persion", "post", {
	"status": true,
        "msg": "@word(3, 10)",
	"data|10": [{
		"id": "@natural(100, 1010)",
		"brand": "@word(3, 10)",
		"firm": "@word(3, 10)"
	}]
});

```

