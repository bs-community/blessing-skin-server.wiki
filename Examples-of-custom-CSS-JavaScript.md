# 【自定义 CSS JavaScript】功能的一些实例

## 自定义登录/注册页背景图片

CSS（自行按需修改）：

```css
/* 修改成自己的图片地址 */
.login-page {
    background-image: url("http://i2.muimg.com/1949/e560362e63a9080e.png");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center 0;
}
```

## 自定义首页顶栏文字颜色

配合上一条使用，使用深色背景图片时会用到。

```css
.transparent .container .navbar-header a,
.transparent .container .navbar-collapse a,
.transparent .container a.dropdown-toggle,
.transparent .container span {
    /* 自行修改这里的颜色 */
    color: #f1f1f1 !important;
}
```

## 自定义关闭注册后首页的按钮文字

JavaScript:

```js
// 自定义注册按钮文字
$('#btn-close-register').text('好看吗').prop('href', 'http://baidu.com');
```

CSS:

```css
/* 自定义按钮颜色的 CSS */
#btn-close-register {
    background-color: #0089ff;
    color: #ff1c00;
}
```

## 添加首页导航链接

如果需要添加多个链接，请按照实际情况修改 `links` 数组。

JavaScript:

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

## 用户中心首页积分的动画滚动效果

JavaScript:

```js
$('#score').each(function () {
    $(this).prop('counter',0).animate({
        counter: $(this).text()
    }, {
        duration: 1500, // 动画持续时间，单位毫秒
        easing: 'swing',
        step: function (now) {
            $(this).text(Math.ceil(now));
        }
    });
});
```
