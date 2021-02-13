````
/*
周期任务 读取股票数据追加写入 csv文件逗号分隔
日期 股票 最大 最低 差值 

*/
var schedule = require('node-schedule');
var request = require('request');
var fs = require('fs'); 
schedule.scheduleJob('30 * * * * *', function(){ 
    var list = `sh600000,sh600004`
    request(`http://hq.sinajs.cn/list=${list}`, function (error, response, body) { 
        var ss =new Date().toString().substr(0,24)
        var all=body.split(";").map(e=>{
            if(!e.trim()) return;
            var str=e.trim().replace('"','').replace('"','').replace('var hq_str_','')
            var arr = str.split(",")
            var obj = {
                date:Date.now(),code:arr[0].split("=")[0],name:arr[0].split("=")[1],
                max:arr[4],min:arr[5],diff:eval(`${arr[4]}-${arr[5]}`).toFixed(2),
            }
            ss+=`,${obj.code},${obj.max},${obj.min},${obj.diff},`
        }) 
        fs.writeFileSync('gp.csv', ss)
    });  
});
 
 




````