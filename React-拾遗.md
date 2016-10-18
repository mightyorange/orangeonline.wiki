## Component
1. propTypes是对象让你可以为每个传入组件的属性添加类型检查。

        propTypes: {  
          component: React.PropTypes.any,  
          loaded:    React.PropTypes.bool.isRequired,  
          options:   React.PropTypes.object }  

  isRequired标签可以让某个属性成为必须提供的属性

## History & Location

1. History is created by 'create History' method.

2. History provides bunch of method to manipulate the URL.

3. GetCurrentLocation to generate a Location object which contains the current URL information. 

4. Location refered above is also a subset of Window.location prop.