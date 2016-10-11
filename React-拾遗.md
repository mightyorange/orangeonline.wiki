1. propTypes是对象让你可以为每个传入组件的属性添加类型检查。

        propTypes: {  
          component: React.PropTypes.any,  
          loaded:    React.PropTypes.bool.isRequired,  
          options:   React.PropTypes.object }  

isRequired标签可以让某个属性成为必须提供的属性