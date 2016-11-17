# 表单

1. input标签上可以设置required, min, max各种规则，对input的验证是实时的，浏览器会实时设置input.validity属性。
2. form元素上没有validity属性，但可以设置onValidate属性来规定form提交时会不会验证其内Input.validity属性都为true。