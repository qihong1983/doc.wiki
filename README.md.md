#  前端技术方案讨论
> 大胆试错，拥抱变化

## react 

### 为什么要用react


|  lib  | star        | watch           | fork  | iusse |
|------:| ----------- |:---------------:| :-----:| :-----:|
|react  | 78,546      | 5,036           | 14,873| 296 |
| vue   |70,380      | 3,911           | 10,222| 45 |
| angular|28,792      | 2,691           | 72,202|1,843 |
| jQuery |46,718      | 3,496           | 13,688|78 |


## 技术栈


|  技术栈(提升）ㄨ          | 技术栈(保守) √   |
|:------------------:| :----------------: |
| nginx  转发            |                   |
| nodejs(express)            |                   |
| react               | react              |
| react-router （恶梦）      |react-router （恶梦）       |
| history       |hash                     |
| 动态路由切割         |   动态路由切割                  |
| redux              |redux               |
| SSR（Server-sent Events）  |                    |
| antd        |antd         |
| es7-fetch          | es7-fetch / reqwest       |
|     cors      |           |
|     token      |           |
|     webpack      |   webpack        |
|     mockjs      |   mockjs        |
|     TaffyDB      |   TaffyDB        |
| jQuery          | jQuery           |
| echarts          | echarts           |
| pm2          |           |
|           |  webpack-dev-server         |


##  cors + token

> 初次需要后端帮忙--正式环境和测试环境服务器部署规范和管理规范,nginx转发等配置

- token文档： jwt.io

- 前端需要独立部署

- 前端域名访问产品，后端域名访问数据


### 从开发布局角度个人认为利大于弊

|  后端 java(数据）   |  cors + fetch |
|:------------------:| :----------------: |
| java 数据接口api   | PC Web              |
|                   | h5(m站)             |
|                   | 微信小程序           |
|                   | 移动端              |
|                   | 其它                |


## SSR(Server-sent Events)

> nodejs(express) + react + react-router + redux

> 首屏同构直出

> 优势 -- 首屏秒开 

### 风险
- 图表比较复杂,没有踩用ssr做过demo

### 四点提升

1. 首屏 nodejs通过内网向java发送ajax 请求和渲染。直接输出html
2. 避免客户端浏览器js阻塞 延时渲染
3. 方便使用history路由
4. 对SEO友好

## history 和hash路由

- hui.netease.com
- github.com

| history   |  hash |
|:------------------:| :----------------: |
| http://hosts/channelData/3   | http://host/index.html#/channelData?id=3 |
| 短链接（安全）              | 短链接会将#后面的截取掉           |
| 需要在后端做url重定向 | 不需要后端来做url重定向           |
| url更简洁                  | url符号后缀比较多?=&#和.do、.html等    |







## demo
> 为什么打包分享，我觉得这可以是一套体系

- token四个接口
- 后端304缓存
- 非同构的demo
- 同构的demo
- 微信小程序





 


