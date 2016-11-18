# 表单

1. input标签上可以设置required, min, max各种规则，对input的验证是实时的，浏览器会实时设置input.validity属性。
2. form元素上没有validity属性，但可以设置onValidate属性来规定form提交时会不会验证其内Input.validity属性都为true。
3. JS提交表单和submit按钮提交表单的区别：

代码：
    <form name="testform" action="jsref_onsubmit.asp"
    onsubmit="alert('Hello ' + testform.fname.value +'!')"> //JS提交不会触发onsubmit事件，Submit按钮提交会触发
    
    What is your name?<br />
    <input type="text" name="fname" />
    <input type="submit" value="Submit" /> // JS提交不会将这个按钮的value值一并提交，因为没有点击这个按钮
    <input type="button" name="btn" value="btn" onclick="test()" /> // 如果这个按钮上添加了value，则JS提交时会一并提交按钮的    value值。
    </form>

    <script>
    function test()
    {
        document.getElementById("myform").submit();    
        alert('This form has been submitted via JS method.');
    }
    </script>