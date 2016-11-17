import React, { Component } from 'react';
import { Router, Link } from 'react-router';
import {Table, Icon} from 'antd';


var that;

function deleteCandidate (id) {
  console.log('即将删除：', id)
}

function modifyCandidate (id) {
  that.context.router.push('/candidates/'+id+'/modify');
}


export default class CanditatesTable extends Component{
  constructor(props,context){
    super(props);
    context.router;
    that = this;
  }


  render () {
    let data = this.props.data;
  	return (
      <table>
        <thead>
            <tr className="row">
                <th className="col-xs-3">姓名</th>
                <th className="col-xs-3">申请日期</th>
                <th className="col-xs-3">应聘岗位</th>
                <th className="col-xs-3">来源</th>
                <th className="col-xs-3">类型</th>
                <th className="col-xs-3">操作</th>
            </tr>
        </thead>
        <tbody>
            {data.map(candidate => 
                <tr>
                    <td>{data.name}</td>
                    <td>{data.apptime}</td>
                    <td>{data.job}</td>
                    <td>{data.source}</td>
                    <td>{data.substage}</td>
                    <td>
                      <a onClick = {() => deleteCandidate (data._id)}>删除{record.name}</a>
                      <a onClick = {() => modifyCandidate (data._id)}>修改</a>
                    </td>
                </tr>
            )}
        </tbody>
      </table>)
  }
}

CanditatesTable.contextTypes = {
    router: React.PropTypes.object.isRequired
};


