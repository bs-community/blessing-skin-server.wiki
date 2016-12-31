#「自定义 CSS JavaScript」功能的一些实例

### 自定义关闭注册后首页的按钮文字

```js
// 自定义注册按钮文字
$('#btn-close-register').text('好看吗').prop('href', 'http://baidu.com');
```

```css
/* 自定义按钮颜色的 CSS */
#btn-close-register {
    background-color: #0089ff;
    color: #ff1c00;
}
```

### 添加首页导航链接

如果需要添加多个链接，请按照实际情况修改 `links` 数组。

```js
(function($) {
    // 需要添加的链接
    var links = [
        '<li><a href="http://baidu.com">傻逼</a></li>',
        '<li><a href="https://prinzeugen.net">智障</a></li>'
    ];

    // 0 为从「首页」开始添加，1 为从「皮肤库」开始，以此类推
    var offset = 1;

    var dom = $($($('ul.nav.navbar-nav')[0]).children()[offset]);

    links.forEach(function(link) {
        dom.after(link);
    });
})(jQuery);
```