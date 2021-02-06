``` for record some imgs 
<template>
  <div id="app">
     <el-row >
        <el-col :span="8" style="height:50px"> 
            
		 
        </el-col>
         <el-col :span="8" style="height:50px"> 
           
			   <h3>boook</h3>
		 
        </el-col>
        <el-col :span="2" style="height:50px"> 
           
			   <el-button >打开导航</el-button>
		 
        </el-col>
        <el-col :span="2" style="height:50px"> 
           
			   <el-button   @click="saveFile">保存文件</el-button>
		 
        </el-col> 
    </el-row> 
    <el-row style="height:800px">
        <el-col :span="12" > 
            
   <el-table  :data="tableData"   :default-sort = "{prop: 'leavel', order: 'descending'}" 
   :cell-style="cellStyle"
   :row-click="rowClick"
   
   style="width: 100%"     max-height="250">
    <el-table-column fixed  prop="id" label="ID"  width="120"> </el-table-column>
	<el-table-column prop="leavel" label="级别"  width="60" sortable > </el-table-column>
	<el-table-column prop="state" label="状态"  width="50" :formatter="formatter" > </el-table-column>
    <el-table-column prop="title"   label="标题"    width="120">     </el-table-column>
    <el-table-column prop="desc"  label="描述"  width="220">     </el-table-column>
    <el-table-column       fixed="right"       label="操作"       width="40">
      <template slot-scope="scope">
        <el-button @click.native.prevent="deleteRow(scope.$index, tableData)"  type="text"           size="small"> 删除</el-button>
      </template>
    </el-table-column>
  </el-table>
  
        </el-col>
         <el-col :span="12" > 
            <el-form ref="form" :model="form" label-width="80px">
  <el-form-item label="标题">
    <el-input v-model="form.title"></el-input>
  </el-form-item>
  
  <el-form-item label="描述">
    <el-input v-model="form.desc" type="textarea" :rows="4"></el-input>
  </el-form-item>
  <el-form-item label="等级">
   <el-input-number v-model="form.leavel" :min="1" :max="100000" ></el-input-number>
  </el-form-item>
   
   
  <el-form-item label="状态">
     <el-switch  v-model="form.state" active-color="#13ce66" inactive-color="#ff4949"> </el-switch>
  </el-form-item>
    <el-form-item label="图片"> 
	
	<viewer :images="imgs"> 
	   <el-tag  v-for="(item,index) in imgs" :key="index" closable> <img :src='item' />  </el-tag>
	   
	</viewer> 
	   <div class="plus" :style="{background:clickImg?'#ccc':''}" @click="clickImg=!clickImg">
	      <el-popover   placement="right"   width="160"     trigger="hover"   v-model="visible">
  <p>点击可粘贴剪切的图片</p> 
  <el-button slot="reference"><i class="el-icon-picture" style="font-size:30px"/></el-button>
</el-popover>
	   
	   </div>
	   
 
  </el-form-item>
  
  <el-form-item>
    <el-button  @click="clear">清空</el-button>
	<el-button type="primary" @click="save">保存</el-button>
    
  </el-form-item>
</el-form>
		 
        </el-col>
    </el-row>

    
  </div>
</template>

<script>
const clipboard = require('electron').clipboard;
const fs = require('fs');
const path = window.require('path');
var mainPath = path.join(process.env.USERPROFILE,'0.wzskyline.autoSave')
var filePath = path.join(mainPath,'0.data.json')
var imgPath = path.join(mainPath,'img')
if(!fs.existsSync(imgPath)) fs.mkdirSync(imgPath);
if(!fs.existsSync(mainPath)) fs.mkdirSync(mainPath);
if(!fs.existsSync(filePath)) fs.writeFileSync(filePath, JSON.stringify({}))
function asyncFile(filePath,obj) {
    if (!fs.existsSync(filePath)) return mkdir(filePath);
    try{
      return obj ? fs.writeFileSync(filePath, JSON.stringify(obj)) : JSON.parse(fs.readFileSync(filePath));
    }catch(e){
      console.log(' asyncFile error : ', e );
    }
}
var map ={
1:'#00CC33',2:'#00CC66',3:'#00CCCC',4:'#3300CC',5:'#660000'}
export default {
  name: "App",
  components: {},
  data() {
    return {
	visible:false,
	   clickImg:false,
	   form:{},
	   tableData: [ ],imgs: [ ],
    };
  },
  mounted() {
     var _this = this;
     //this.db.defaults({posts: [], user: {}, count: 0}).write();
     document.addEventListener('paste',(event)=>{
	    if(!_this.clickImg)return;
		var imgBase64 = clipboard.readImage().toDataURL();
		var data = imgBase64.replace(/^data:image\/\w+;base64,/, "");
		if(data){
		  var name =`${imgPath}/${Date.now()}.png`;
		  fs.writeFileSync(name,new Buffer(data,'base64'));
			console.log(name)
		  	_this.imgs.push(name);
		} 
     })
  },
  created(){
     var str = fs.readFileSync(filePath,'utf8');
	  
     //this.tableData = str? JSON.parse(str):[];
	 
	 this.tableData =  JSON.parse(str) 
	 console.log(str,this.tableData)
  },
  methods: {
      rowClick(row){
	   this.form = row;
	   this.imgs= row.imgs ? row.imgs.split(','):[]
	   this.clickImg =false;
	  },
      deleteRow(index, rows) {
	    this.$confirm('确认删除？')
          .then(action => { 
             rows.splice(index, 1);
          }) 
      },
	    cellStyle(obj){ // row, column, rowIndex, columnIndex
		   console.log(obj)
		  if(obj.columnIndex ==1){ 
			return { color:map[(obj.row.leavel+"").length] }
		  }
		  if(obj.columnIndex ==2){
		    return { color:obj.row.state?'green':'red'}
		  }
		},
		formatter(row, column, cellValue, index){
		  return row.state?'已完成':'未完成'
		},
	   deleteImg(index){this.imgs.splice(index, 1);},	
	   clear() {
	    this.imgs=[];
		this.form={};
		this.clickImg= true;
	   },
	   save() {
	    if(!this.form.title){
		  var div = document.querySelector('div[role="alert"]')
		  if(div) div.parentNode.removeChild(div);
		  return this.$message.info("请输入标题")
		} 
		this.form.imgs = this.imgs.join();
        if(this.form.id){
		
		}else{
		   this.form.id = Date.now();
		   this.tableData.push(this.form)
		}
		this.clear();
      },
	  saveFile(){
	    fs.writeFileSync(filePath, JSON.stringify(this.tableData))
	  },
     enterSend(e){
	  if(e.ctrlKey ==/Ctrl/.test(this.mod)  ){
	   console.log(e)
	  }
	 },
  },
};
/*
var mainPath = path.join(process.env.USERPROFILE,'0.wzskyline.autoSave')
if(!fs.existsSync(mainPath)) fs.mkdirSync(mainPath);

@keyup.ctrl.enter.native ="enterSend"
@keyup.enter.exact.native ="enterSend"
if(e.ctrlKey ==/Ctrl/.test(this.mod) || !e.ctrlKey ==/Ctrl/.test(this.mod) )

vue ref='scroll' @mousewheel="handScroll"
this.ref.scroll.addEventListener('scroll',this.handScroll)
this.ref.scroll.scrollTop=this.ref.scroll.scrollHeight
*/
</script>

<style>
body { 
  display: flex;
  justify-content: center;
    
}
.plus {
  padding:10px 10px 10px 10px; 
  display: inline-block
}
.el-message{top:20px!important}
.el-tag>img{ height:50px;width:50px}
.el-tag{height:50px!important} .el-icon-close{top:-40px!important}
td{ padding:0!important;height:30px!important}
.cell{padding:0!important}
</style>
```