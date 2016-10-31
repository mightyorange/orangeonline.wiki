# ECMA 6

1. const { activeA, activeB, activeC } = store.getState();
2. 
   初始状态里已经有设置过showUpdated, showPopup

    let showPopup = true; 
    let showUpdated = undefined; 
    this.setState({showUpdated, showPopup}); 

//equals to 

    this.setState({showUpdated: false, showPopup: true}); 

# 调用函数时this的指向

## 函数调用
    foo();
这里 this 也会指向全局对象。

## 方法调用
    test.foo(); 
这个例子中，this 指向 test 对象。

## 常见误解

尽管大部分的情况都说的过去，不过第一个规则（译者注：这里指的应该是第二个规则，也就是直接调用函数时，this 指向全局对象） 被认为是JavaScript语言另一个错误设计的地方，因为它从来就没有实际的用途。

    var Foo = {method: null} 
    Foo.method = function() { 
        console.log(this); //执行到这里时，还是方法调用模式
        function test() { 
            console.log(this) // this 将会被设置为全局对象（译者注：浏览器环境中也就是 window 对象） 
        } 
        test(); // 执行到这里的时候，调用test属于函数调用模式
    } 

    Foo.method(); 
    // Result: 
    // Object: Foo
    // Object: Window

一个常见的误解是 test 中的 this 将会指向 Foo 对象，实际上不是这样子的。

