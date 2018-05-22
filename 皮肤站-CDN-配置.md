启用「静态文件 CDN」插件后（[如何安装插件？](https://github.com/printempw/blessing-skin-server/wiki/%E5%A6%82%E4%BD%95%E5%AE%89%E8%A3%85%E6%8F%92%E4%BB%B6)），可自建或使用他人搭建好的 CDN 服务，皮肤站所有的静态文件（CSS/JS）都会从 CDN 请求，可减轻源站的负担。

### 如何自建皮肤站 CDN？

将皮肤站源码（必须是编译后的，直接从 GitHub 上下的源码不行） `/resources/assets` 目录下的文件全部复制到你的 CDN 服务器的某个你喜欢的地方，并保证它们能被外界访问到。

按照你的具体情况，填写插件配置中的「CDN 地址」。如果你把资源文件放在 CDN 服务器上的某个子目录中的话，「CDN 地址」里也要带上那个子目录。

不知道怎么填写才对？访问 `{你应该填写的地址}/dist/js/app.js`，如果正常显示，那就可以了。

### 目前可用的公共 CDN

由第三方维护，选择其中一个地址填入「静态文件 CDN」插件配置页面中即可。

#### 1.

```
https://resources.zqstudio.top
```

#### 2.

```
https://bs.honokacloud.com
```

> This site is hosted by HonokaCloud. 
> If you wish to donate, you can [buy me a coffee](https://buymeacoff.ee/dzpaji).

欢迎提交新的公共 CDN 源。

