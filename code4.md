1. Big Stage Bind with Substage--> document.forms[0].fname.checked=true --> calling handleFilterClick
2. Component Fetch Stage constructor
3. Stage Display Change: Click --> Bind with Substage
        (Change ClassName --->  a. Clear All Stage ClassName b. Set Active Class)

constructor(props,context){
    super(props);
    context.router;
    this.state = {
        current:this.props.location.query.stage,
        currentJobKind: null,
        stageClass: {
            0:null ,1:null ,2:null ,3:null
        },
        currentDepartment: null;
    };
}

const stageMap = [
    [1,2],
    [3,4],
    [5,6],
    [7,8]
]　// stage mapping substage, 必须要和substage的html结构按顺序对应

handleFilterClick() {
    {
        let filter = document.forms[0].substage;
        let txt;
        let checkedFilterID = [];
        if (filter.length == 0) { txt = '' } else { txt = "?" };
        for (let i = 0; i < filter.length; ++i) {
            if (filter[i].checked) {
                checkedFilterID.push(filter[i].id);
                txt = txt + "&metadata.substage=" + filter[i].id
            }
        if (this.state.currentJobKind) { txt='?department=' + this.state.currentJobKind + txt }
        console.log(txt);
        //if (contains(stageMap, checkedFilterID)) {}
        this.setState({stageClass:{0:null ,1:null ,2:null ,3:null}}); // 清掉原来的状态
        stageMap.forEach(item, index => {
            if (contains(checkedFilterID, item)) {this.setState({stageClass[index]:'active'})}
        })

        this.props.fetchInstances(txt);
        }
    }
}


contains (BigArray, SmallArray)　{
    let result;
    for (let i = 0; i < SmallArray.length; i++) {
        if (BigArray.indexOf(SmallArray[i]) >= 0) {
            result = true;
            continue;
        }
        else {
        result = false;
        break;
        }
    }
    return result;
}