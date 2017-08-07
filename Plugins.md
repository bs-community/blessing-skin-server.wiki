Blessing Skin 提供了强大的插件系统，你可以通过各种各样的插件来为您的皮肤站添加各种各样的功能（e.g. 对接论坛/登录系统、用户注册需要验证邮箱、添加举报功能）。

## 都有哪些插件？

官方的（我自己开发的）插件列表在这里：[官方插件列表](https://github.com/printempw/blessing-skin-server/wiki/%E5%AE%98%E6%96%B9%E6%8F%92%E4%BB%B6%E5%88%97%E8%A1%A8)

还有其他一些第三方开发的插件可以在 [插件市场](http://plugin.gplane.win/home/market) 中查看。

## 如何使用插件？

### 1. 手动安装

下载打包好的插件压缩包（官方插件可以在 [这里](https://coding.net/u/printempw/p/blessing-skin-plugins/git/tree/master/dist) 下载），解压至皮肤站根目录下的 `plugins` 目录，并前往「管理后台 > 插件管理 > 已安装」中启用该插件即可。

### 2. 使用「插件市场」

感谢 [@g-plane](https://github.com/g-plane/) 开发的插件市场，让我们可以方便地一键安装几乎所有的插件。一般来说，「插件市场」这个插件已经打包在皮肤站的安装包里了，直接在后台启用即可（如果没有，去 [这里](https://github.com/g-plane/unofficial-plugins-market/releases) 下载压缩包，按照上面 手动安装 的方法安装即可）。

使用插件市场，可以直接浏览所有可用的插件，并且可以一键下载启用。

插件市场的使用文档：https://github.com/g-plane/unofficial-plugins-market/blob/master/README.md

## 有个插件把我的皮肤站搞崩溃了，怎么办？

直接去 `plugins` 下把该插件对应的文件夹删除即可，皮肤站会自动检测并停止加载该插件。

## 我想要开发插件，怎么入门？

推荐查阅由 [@g-plane](https://github.com/g-plane/) 编写的 [Blessing Skin 插件开发文档](https://github.com/g-plane/blessing-skin-plugin-docs)

这里有一个我写的 [示例插件](https://github.com/printempw/blessing-skin-plugins/tree/master/example-plugin)，其源码其中包含了皮肤站提供 API 大部分的使用示例，你可以拿它来练手，或者直接基于它开发新的插件。

