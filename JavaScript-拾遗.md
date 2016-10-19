# ECMA 6

1. const { activeA, activeB, activeC } = store.getState();
2. 
   初始状态里已经有设置过showUpdated, showPopup

    let showPopup = true; 
    let showUpdated = undefined; 
    this.setState({showUpdated, showPopup}); 

//equals to 

    this.setState({showUpdated: false, showPopup: true}); 