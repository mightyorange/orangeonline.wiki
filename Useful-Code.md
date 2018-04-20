# 判断浏览器类型和屏幕大小选用不同的css
    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

    <html xmlns="http://www.w3.org/1999/xhtml">

    <head>

        <meta http-equiv="Content-Type" content="text/html; charset=gb2312" />

        <title>根据判断浏览器类型屏幕分辨率自动调用不同CSS的代码</title>

        <link href="" rel="stylesheet" type="text/css" />

        <script language="jscript">

        if (window.navigator.userAgent.indexOf("MSIE")>=1)

        {

        var IE1024="style1.css";

        var IE800="style2.css";

        var IE1152="css1.css";

        var IEother="css1.css";

        ScreenWidth(IE1024,IE800,IE1152,IEother)

        }else{

        if (window.navigator.userAgent.indexOf("Firefox")>=1)

        {

        //如果浏览器为Firefox

        var Firefox1024="style1";

        var Firefox800="style2.css";

        var Firefox1152="css1.css";

        var Firefoxother="css1.css";

        ScreenWidth(Firefox1024,Firefox800,Firefox1152,Firefoxother)

        }else{

        //如果浏览器为其他

        var Other1024="css1.css";

        var Other800="css1.css";

        var Other1152="css1.css";

        var Otherother="css1.css";

        ScreenWidth(Other1024,Other800,Other1152,Otherother)

        }

        }

        function ScreenWidth(CSS1,CSS2,CSS3,CSS4){

        if ((screen.width == 1024) && (screen.height == 768)){

        setActiveStyleSheet(CSS1);

        }else{

        if ((screen.width == 800) && (screen.height == 600)){

        setActiveStyleSheet(CSS2);

        }else{

        if ((screen.width == 1152) && (screen.height == 864)){

        setActiveStyleSheet(CSS3);

        }else{

        setActiveStyleSheet(CSS4);

        }}}

        }

        function setActiveStyleSheet(title){document.getElementsByTagName("link")[0].href=""+title;}

        </script>

    </head>

    <body>
        如何根据浏览器选择不同css？比如我有3个CSS文件，如果客户端是IE6，则使用CSS1，如果客户端是IE7或者IE8,则用CSS2，如果客户端是FIREFOX，则使用CSS3。 从网上找了下，有如下说法
    </body>

    </html>


# 判断字符串或数组里是否含有指定字符或元素

`String(value).indexOf('Something') >= 0;`

`[1, 2, 3].indexOf(1) >= 0;`

`[1, 2, 3].includes(1);`

# UsefulLinks

React-Native Safari View， Linking使用方法
https://rationalappdev.com/logging-into-react-native-apps-with-facebook-or-google/