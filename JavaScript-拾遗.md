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


# JavaScript 自动断句

## 自动插入分号：

JavaScript 和PHP一样都采用分号作为语句结束的标识。主要作用就是为了分隔语句，如果语句分别旋转在不同的行中，就可以省略分号，因为JavaScript很聪明，会为您在语句结束后自动加入分号。

    var host = 'xiaoxiaozi' 
    var author = 'simaopig' 

    var host = 'xiaoxiaozi' 
    var author = 'simaopig' 

上面的语句是没有问题的，和您自己加分号是一样的。

下面大家再来看下面的例子：

    return  
    { 
        host:xiaoxiaozi; 
    }; 

    return  
    { 
        host:xiaoxiaozi; 
    }; 

再例如：

    function add(a, b) {
        return 
            a + b;
    }
    console.log(add(1, 2));
    // undefined

    function add(a, b) {
        return a + b;
    }
    console.log(add(1, 2));
    // 3

结果不会是您想要的。因为return在 JavaScript里面是一条完整的语句。JavaScript自做聪明的为您加了一个分号，其真正意义变为了如下语句：


    return ; 
    { 
        host:xiaoxiaozi; 
    }; 

    return ; 
    { 
        host:xiaoxiaozi; 
    }; 

所以我们要有一个好的编程习惯，自己加分号，不能相信JavaScript帮您加的，那会引起莫名其妙的问题。

好的习惯就是我们把大括号的左半部分，写在 return 同行。例如下面的写法


    return {
        host:xiaoxiaozi;
    };
    return {
        host:xiaoxiaozi;
    };

# 数组
## 数组方法
另外还有几个, 应该都算是函数式的风格:

    .every(function)  返回是否每个元素都符合 function 的要求 
    .some(function)   返回是否至少存在一个元素满足 function 的要求 
    .find(function)   返回第一个符合 function 要求的数组元素值, 注意返回的是 Value 不是 index. 

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#Iteration_methods


# bind 方法
1. bind方法语句写完之后，可以再跟一个括号，该括号里的内容也会是原函数的参数

`      function A (a, b, c) {  `
        `console.log(a, b, c)  `
    `}  `
    `A (1, 2)(3) // 1, 2, undefined;  直接跟两个括号是错误的 `
    `A.bind(this, 1, 2)(3) // 1, 2, 3;  但是Bind方法可以 `
