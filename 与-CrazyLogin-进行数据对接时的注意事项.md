如果你正打算将皮肤站对接至 CrazyLogin 且加密方式为默认的 `CrazyCrypt1` 时（不是用这个加密方式的可以不用看了），请仔细阅读以下的注意事项，否则你有可能遇到各种神秘的错误。一般来说，你的使用流程是这样的：

1. 修改 `.env` 中的 `PWD_METHOD` 为 `CrazyCrypt1`；
2. 执行安装操作，登录管理员账号；
3. 启用「数据对接」插件并 [正确填写配置](https://github.com/bs-community/blessing-skin-server/wiki/%E5%A6%82%E4%BD%95%E5%A1%AB%E5%86%99%E6%95%B0%E6%8D%AE%E5%AF%B9%E6%8E%A5%E9%85%8D%E7%BD%AE)；
4. 绑定游戏角色名；
5. 完成。

![绑定](https://img.blessing.studio/images/2017/06/28/snipaste_20170628_181701.png)

**但是！**

由于 `CrazyCrypt1` 这破算法中把角色名当成盐（SALT）来用，所以如果你从一开始就使用 `CrazyCrypt1` 算法的话，就会出现奇怪的问题。比如说你在「绑定游戏角色名」后，「登出」再重新登录的话，就会提示「密码错误」。

如果你不幸中招，该怎么办呢？

## 解决方法（一）

修改「数据对接」插件的配置时，将「重复处理」选项的值改为「用目标程序上的用户数据覆盖皮肤站」（如下图）。

![duplicate](https://img.blessing.studio/images/2017/06/28/image.png)

这样在登录时皮肤站就会自动帮你把 CrazyLogin 数据库中的密码同步过来，并覆盖掉皮肤站上的密码。这样你就可以直接使用游戏中的登录密码登录皮肤站了（前提是 CrazyLogin 数据库中要有你绑定的那个角色）。

## 解决方法（二）

除了上述方法，也有个更高端些的方法。继续操作前请先打开「数据对接」配置中的「记录详细日志」选项。如果不慎登出，无法访问配置页面的，可以进入皮肤站数据库的 `options` 数据表，找到 `option_name` 为 `da_verbose_log` 的选项，并将这条记录的 `option_value` 值改为 `true` 即可。

开启日志记录后，尝试登录一次（会提示密码错误），然后打开日志文件 `/storage/logs/laravel.log`，翻到最底下，一般来说会有一条日志的格式类似于这样：

```
[2017-06-28 18:08:33] production.INFO: [DataIntegration][621sama] Password hashed with salt(username): [621sama], Hash: [3911a31a…略…84539dce], Expecting: [a741cfb6…略…91df738e]  
```

其中 `[DataIntegration][621sama]` 中那个 `621sama` 应该是你绑定的游戏 ID，不要找错日志了。找到日志后，把其中 `Hash:` 后面跟着的括号里那一串字符复制下来（不包括方括号），然后进入皮肤站数据库 `users` 数据表，将这一串字符设置为你的 `password` 字段内容。

![replace](https://img.blessing.studio/images/2017/06/28/imageabc2e.png)

具体怎么进数据库，怎么定位你的用户记录，怎么修改字段内容我就不赘述了。
