# PROMISE NOTE TO BE EDITED

1. 修改的pdf整理进OneNote 
2. 下面的代码贴进OneNote 


    var p2 = new Promise(function(resolve, reject) {
      reject(1);
    });
    
    p2.then(function(value) {
      console.log('fulfill function has been actived'); 
    }, function(value) {console.log('rejected function has been actived')}).then(function(value) {
      console.log('fulfill2 function has been actived'); 
    }, function(value) {console.log('rejected2 function has been actived')})
result: 

    VM99:7 rejected function has been actived
    VM99:8 fulfill2 function has been actived