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


## 技术栈保守的目录结构


``` 

/**
 * 整体是线性目录结构
 */

.
├── build                                                                       # 打包后的js文件
│   ├── index.html
│   └── webpack.assets.js                                   
├── package.json
├── src                                                                         # 源文件
│   ├── actions                                                                 一、redux 的actions 
│   │   ├── profileList
│   │   │   ├── profileList.js
│   │   └── userList
│   │       └── userList.js
│   ├── app.js                                                                  二、入口文件app.js
│   ├── common                                                                  三、公共文件
│   │   ├── chartConfigs.js                                                     1、echarts 全局配置模板
│   │   └── utils.js                                                            2、全局方法
│   ├── components                                                              四、页面组件
│   │   ├── data
│   │   │   └── data.js
│   │   ├── dataLeftNav
│   │   │   └── dataLeftNav.js
│   │   ├── kpi
│   │   │   ├── kpiDetail.js
│   │   │   └── kpi.js
│   │   ├── main.js                                                             1、组件入口文件
│   │   ├── noAllow                                                             2、没有权限显示的组件
│   │   │   └── noAllow.js
│   │   ├── profile                                                             3、用户概况
│   │   │   └── profileList.js
│   │   ├── topNav                                                              4、顶部导航
│   │   │   └── topNav.js
│   │   ├── user                                                                5、用户列表
│   │   │   └── userList.js
│   │   └── userLeftNav                                                         6、用户左侧导航
│   │       └── userLeftNav.js
│   ├── mock                                                                    五、模拟接口
│   │   ├── common                                                              1、全局接口
│   │   │   └── global.js
│   │   ├── profileList                                                         2、用户概况模块所需要的接口
│   │   │   └── profileList.js
│   │   └── userList                                                            3、用户列表模块所需要的接口
│   │       ├── systemUser.json
│   │       └── userList.js
│   ├── reducers                                                                六、redux的reducer
│   │   ├── data.js
│   │   ├── profileList                                                         1、用户概况模块所需要的数据
│   │   │   ├── profileList.js
│   │   │   ├── Result.js
│   │   │   └── TableColumns.js
│   │   └── userList                                                            2、用户列表所需要的数据
│   │       ├── addUser.js
│   │       ├── list.js
│   │       ├── listParam.js
│   │       └── listTable.js
│   ├── routers                                                                 七、路由配置
│   │   └── config.js                                                           1、路由配置文件
│   └── theme                                                                   八、页面样式所存放的文件
│       ├── antd.css                                                            1、antd样式
│       ├── channel.less                                                        2、改变后的全局样式
│       ├── profile                                                             3、用户概况所需要的样式
│       │   └── profile.css                                     
│       └── topNav                                                              4、顶部导航所需要的样式
│           └── topNav.css
├── templates                                                                   # 页面模板
│   └── demo.html                                               
├── webpack.config.js                                                           # 本地环境
├── webpack.push.config.js                                                      # 测试环境和生产环境
└── yarn.lock                                                   

```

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





 


