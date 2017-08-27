提问之前请先看看你的问题是否在以下列表中：

###  `.env` 文件在哪？

请自行把 `.env.example` 文件重命名为 `.env`（Windows 用户请重命名为 `.env.`，最后的点会自动消失）。

如果看不到 `.env.example` 这个文件，请打开你文件浏览器的「显示隐藏文件（以 `.` 开头的文件）」的选项。

### 浏览器只显示 500 错误，没有详细报错

请查看 `/storage/logs` 目录下是否有日志文件，如果没有，说明是你文件权限设置错误。请在皮肤站根目录下运行 `chown -R www ./`。（`www` 换成您的服务器上相应的用户，如 `apache` 等）

如果有，就不会只显示 500 错误了，除非你自行修改了文件。

### 目录下没有 `setup` 这个文件夹啊，怎么访问？

这是因为 Blessing Skin v3 使用了 URL 重写来实现路由功能（即俗称的伪静态），具体请自行搜索。

### 报 404 错误

如果你可以访问首页，其他页面都是 404，请检查你的 URL 重写（伪静态）规则**是否生效**。

如果你是安装在子目录，请继续往下看。

如果所有页面（包括 `/index.php`）都是 404，请检查你自己的 Web 服务器配置。

### 只有图片无法显示，其他都正常

请参考：[图片无法显示](https://github.com/printempw/blessing-skin-server/issues/46)

### 如何将皮肤站安装在子目录？

你只需要修改站点的重写规则。

- Nginx

```
location /子目录名称 {
    try_files $uri $uri/ /子目录名称/index.php?$query_string;
}

# Protect .env file
location ~ /子目录名称/\.env {
    deny all;
}
```

- Apache

修改 `.htaccess` 中的 `RewriteBase /` 为 `RewriteBase /子目录名称`。

### 如何对接 Authme/CrazyLogin/Discuz？

请去插件市场下载数据对接插件。

### 上传的皮肤跑哪里去了？

皮肤文件都被重命名为文件的 SHA256 Hash 并保存至 `/storage/textures` 文件夹下。你可以直接使用图片查看软件打开它们。

### 那我要怎么直接访问皮肤文件？

皮肤站提供了各种 API 让你能够获取指定的皮肤文件。当然如果你只是想要在游戏内显示皮肤的话，直接给 Mod 提供一个 JSON Profile 的地址即可，其他操作 Mod 会替你自动完成：[Mod 配置](https://github.com/printempw/blessing-skin-server/wiki/Mod-%E9%85%8D%E7%BD%AE)

```
# 获取玩家的皮肤/披风
example.com/{skin|cape}/{username}.png
# 指定获取玩家的 Steve/Alex 模型的皮肤
example.com/skin/{username}-{steve|alex}.png
# 通过材质 ID 获取皮肤
example.com/raw/{tid}.png
# 通过材质 Hash 获取皮肤
example.com/textures/{hash}
```

### 忘了密码咋办

1. 使用皮肤站自带的「找回密码功能」
2. 使用一个「新密码」注册一个新用户，然后在数据库 `users` 表中用新注册用户的 `password` 字段内容替换掉你原来那个用户的 `password` 字段。替换完成后你就可以使用「新密码」登录你原来的账户了。
3. 注意，第二条在对接 CrazyLogin 时**无效**。

### 手贱开了邮箱验证咋办？

1. 删除 `plugins` 目录下的 `register-email-validation` 文件夹
2. 清空或按需修改数据库 `options` 表中的 `plugins_enabled` 的值

### 如何设置第二个超级管理员？

去皮肤站数据库 `users` 表那个用户记录的 `permission` 字段设置为 `2`。

```
Permission 字段说明

0  正常
-1 封禁
1  管理员
2  超级管理员
```

### 如何同时对接论坛和登录插件？

皮肤站对接至论坛，登录插件也对接至论坛即可。

------------------

如果你看完了上面的 FAQ，并**确定这些都不是你出现的状况**，你可以报告 BUG 了。报告时请提供如下信息：

1. Blessing Skin 版本
2. PHP 版本
3. Nginx/Apache/IIS 版本，数据库版本
4. 什么情况下出现的？（包括当时的 URL）

不提供详细信息的单纯的抱怨将不会被理会 :) 感谢你的配合
