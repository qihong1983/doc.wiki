# 渐进式网页应用 PWA (Progressive Web Apps)

> 这是 2016 年，Google I/O 大会上提出一个的概念。这并不是描述一个技术，而是一些技术的合集。

## 分享的目的

## 12点价值


1. 纯网页技术实现的app应用
1. ui界面不需要经过java或oc的编辑   
1. 不需要打包，上传到appStore里或安卓机锋市场等. 
1. 不需要通过appStore和安卓机锋市场审核app
1. 用户不需要下载安装
1. 用户可以在安装前就体验你的 app
1. 用户会受到‘安装’的提示，点击安装会增加一个图标到用户首屏。
1. 被打开时，PWA 会展示一个有吸引力的闪屏。
1. chrome 提供了可选选项，可以使 PWA 得到全屏体验。
1. 必要的文件会被本地缓存，因此会比标准的web app 响应更快（也许也会比native app响应快）
1. 接收推送通知 
1. PC web 可适用，本机测试了一下chrome 和 firefox

## 缺点 
- 门槛不低（要求 HTTPS；Service Worker也需要学习）
- 浏览器支持（主要是Safari不愿意支持，只是在5年计划里提了一嘴）
- 用户习惯（让用户习惯于网页可以离线工作真不是短期可以达到的）

## 第三方实例演示（便于了解）
> 推送通知没法演示

### 实例 1 将WebApp 图标添加到主屏上
![](https://github.com/qihong1983/doc/blob/master/PWA_%E5%B0%86%E5%9B%BE%E6%A0%87%E5%A1%AB%E5%8A%A0%E5%88%B0%E4%B8%BB%E5%B1%8F%E5%B9%95%E4%B8%8Amp4.gif)
### 实例 2 通过主屏上图标打开的表现

![](https://github.com/qihong1983/doc/blob/master/PWA_%E7%82%B9%E5%87%BB%E5%9B%BE%E6%A0%87%E6%98%BE%E7%A4%BA%E6%BB%A1%E5%B1%8F%E7%9A%84app.gif)

### 实例 3 webpack offline-plugin 插件的表现

![](https://github.com/qihong1983/doc/blob/master/PWA_offline.gif)

### 实例 4 PC Web chrome 和 filefox 断网的表现 ssr+pwa

![](https://github.com/qihong1983/doc/blob/master/PWA_no_network.gif)

### 实例 5 推送通知

![](https://github.com/qihong1983/doc/blob/master/notif.png)

### 实例 6 flipboard 

## 参考文章

1. https://segmentfault.com/a/1190000008880637
1. https://infrequently.org/2015/06/progressive-apps-escaping-tabs-without-losing-our-soul/
1. discipled.me
1. flipboard.com
1. offline-plugin.now.sh
