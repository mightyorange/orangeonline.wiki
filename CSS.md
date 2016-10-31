# CSS 动效
[Try链接](http://www.w3schools.com/css/tryit.asp?filename=trycss3_transition2)

	<!DOCTYPE html>
	<html>
	<head>
	<style>
	div { /* 指定原始属性 */
	    width: 100px;
	    height: 100px;
	    background: red;
	    opacity: 0.5;
	    color: white;
	    -webkit-transition: width 0.2s, height 0.2s, opacity 0.3s; /* 指定将要发生变化的css属性，For Safari 3.1 to 6.0 */
	    transition: width 0.2s, height 0.2s, opacity 0.3s;
	}

	div:hover { /* 指定变化后的属性 */
	    width: 300px;
	    height: 300px;
	    opacity: 1
	}
	</style>
	</head>
	<body>

	<p><b>Note:</b> This example does not work in Internet Explorer 9 and earlier versions.</p>

	<div>This example does not work in Internet Explorer 9 and earlier versions.This example does not work in Internet Explorer 9 and earlier versions.This example does not work in Internet Explorer 9 and earlier versions.This example does not work in Internet Explorer 9 and earlier versions.</div>

	<p>Hover over the div element above, to see the transition effect.</p>

	</body>
	</html>