```
<van-button type="primary">主要按钮</van-button>
<van-button type="info">信息按钮</van-button>
<van-button type="default">默认按钮</van-button>
<van-button type="warning">警告按钮</van-button>
<van-button type="danger">危险按钮</van-button>
<van-cell-group title="分组1">
<van-cell title="单元格" value="内容" size="large" label="描述信息" is-link arrow-direction="down" to="index" />
<van-cell title="单元格" icon="location-o" url="/vant/mobile.html"  />
 
</van-cell-group>
<van-icon name="chat-o" dot color="#1989fa" size="40" size="3rem" /> 
<van-icon name="chat-o" badge="99+" />
<van-image    round width="100" height="100"   fit="contain" src="https://img.yzcdn.cn/vant/cat.jpeg" />
<van-row gutter="20" type="flex" justify="center">
  <van-col span="4">span: 4</van-col>
  <van-col span="10" offset="4">offset: 4, span: 10</van-col>
</van-row>

<van-cell is-link @click="showPopup">展示弹出层</van-cell>
<van-popup v-model="show"  position="top" :style="{ height: '30%' }"  
  round
  closeable
  close-icon-position="top-left">内容</van-popup>
  
  <!-- 最多显示一行 -->
<div class="van-ellipsis">这是一段最多显示一行的文字，多余的内容会被省略</div>

<!-- 最多显示两行 -->
<div class="van-multi-ellipsis--l2">
  这是一段最多显示两行的文字，多余的内容会被省略
</div>

<!-- 最多显示三行 -->
<div class="van-multi-ellipsis--l3">
  这是一段最多显示三行的文字，多余的内容会被省略
</div>
<!-- 上边框 -->
<div class="van-hairline--top"></div>

<!-- 下边框 -->
<div class="van-hairline--bottom"></div>

<!-- 左边框 -->
<div class="van-hairline--left"></div>

<!-- 右边框 -->
<div class="van-hairline--right"></div>

<!-- 上下边框 -->
<div class="van-hairline--top-bottom"></div>

<!-- 全边框 -->
<div class="van-hairline--surround"></div>
Toast('提示内容');
Toast.loading({
 duration:1000,
  message: '加载中...',
  forbidClick: true,
   loadingType: 'spinner',
    position: 'bottom',
});
Toast.success('成功文案');
Toast.fail('失败文案');
Toast({
  message: '自定义图标',
  icon: 'like-o',
});
<van-cell title="选择单个日期" :value="date" @click="show = true" />
<van-calendar v-model="show" @confirm="onConfirm" />

 formatDate(date) {
      return `${date.getMonth() + 1}/${date.getDate()}`;
    },
    onConfirm(date) {
      this.show = false;
      this.date = this.formatDate(date);
    },
	
	<van-field
  v-model="fieldValue"
  is-link
  readonly
  label="地区"
  placeholder="请选择所在地区"
  @click="show = true"
/>
 <van-field v-model="value" label="文本" 
 readonly 
 disabled
  left-icon="smile-o"
    right-icon="warning-o"
	 clearable
	 required
	  error-message="手机号格式错误" // error
 type="tel"   digit  number password
 placeholder="请输入用户名" />
<van-checkbox v-model="checked" shape="square" shape="square" icon-size="24px">复选框</van-checkbox>
<van-datetime-picker
  v-model="currentDate"
  type="date"
   //  year-month   month-day time datetime
  title="选择年月日"
  :min-date="minDate"
  :max-date="maxDate"
/>
<van-popup v-model="show" round position="bottom">
  <van-cascader
    v-model="cascaderValue"
    title="请选择所在地区"
    :options="options"
	active-color="#1989fa"
    @close="show = false"
    @finish="onFinish"
  />
</van-popup>
export default {
  data() {
    return {
      show: false,
      fieldValue: '',
      cascaderValue: '',
      // 选项列表，children 代表子选项，支持多级嵌套
      options: [
        {
          text: '浙江省',
          value: '330000',
          children: [{ text: '杭州市', value: '330100' }],
        },
        {
          text: '江苏省',
          value: '320000',
          children: [{ text: '南京市', value: '320100' }],
        },
      ],
    };
  },
  methods: {
    // 全部选项选择完毕后，会触发 finish 事件
    onFinish({ selectedOptions }) {
      this.show = false;
      this.fieldValue = selectedOptions.map((option) => option.text).join('/');
    },
  },
};

<van-form @submit="onSubmit">
  <van-field
    v-model="username"
    name="用户名"
    label="用户名"
    placeholder="用户名"
    :rules="[{ required: true, message: '请填写用户名' }]"
  />
  <van-field
    v-model="password"
    type="password"
    name="密码"
    label="密码"
    placeholder="密码"
    :rules="[{ required: true, message: '请填写密码' }]"
  />
  <div style="margin: 16px;">
    <van-button round block type="info" native-type="submit">提交</van-button>
  </div>
</van-form>
export default {
  data() {
    return {
      username: '',
      password: '',
    };
  },
  methods: {
    onSubmit(values) {
      console.log('submit', values);
    },
  },
};
<van-cell center title="标题">
  <template #right-icon>
    <van-switch v-model="checked" size="24px"   loading active-color="#ee0a24" inactive-color="#dcdee0" />
  </template>
</van-cell>
<van-nav-bar
  title="标题"
  left-text="返回"
  right-text="按钮"
  left-arrow
  @click-left="onClickLeft"
  @click-right="onClickRight"
/>
<van-tabs  type="card" v-model="activeName">
  <van-tab title="标签 1" name="a">内容 1</van-tab>
  <van-tab title="标签 2" name="b">内容 2</van-tab>
  <van-tab title="标签 3" name="c">内容 3</van-tab>
</van-tabs>
<van-tabbar v-model="active"  active-color="#ee0a24" inactive-color="#000">
  <van-tabbar-item name="home" icon="home-o">标签</van-tabbar-item>
  <van-tabbar-item name="search" icon="search">标签</van-tabbar-item>
  <van-tabbar-item name="friends" icon="friends-o">标签</van-tabbar-item>
  <van-tabbar-item name="setting" icon="setting-o">标签</van-tabbar-item>
</van-tabbar>
<router-view />

<van-tabbar route>
  <van-tabbar-item replace to="/home" icon="home-o">标签</van-tabbar-item>
  <van-tabbar-item replace to="/search" icon="search">标签</van-tabbar-item>
</van-tabbar>
<van-sidebar v-model="activeKey" v-model="activeKey" @change="onChange">
  <van-sidebar-item title="标签名称" dot />
  <van-sidebar-item title="标签名称" badge="5" />
  <van-sidebar-item title="标签名称" badge="99+" />
</van-sidebar>
 <van-grid>
  <van-grid-item icon="photo-o" text="文字" />
  <van-grid-item icon="photo-o" text="文字" />
  <van-grid-item icon="photo-o" text="文字" />
  <van-grid-item icon="photo-o" text="文字" />
</van-grid>
<van-grid :column-num="3">
  <van-grid-item v-for="value in 6" :key="value" icon="photo-o" text="文字" />
</van-grid>
<van-stepper v-model="value" min="5" max="8"   step="2" integer disable-input :decimal-length="1" />
<van-slider v-model="value" range @change="onChange" :min="-50" :max="50" :step="10"  bar-height="4px" active-color="#ee0a24" />
van-radio-group v-model="radio" direction="horizontal">
  <van-radio name="1" checked-color="#ee0a24">单选框 1</van-radio>
  <van-radio name="2"  icon-size="24px">单选框 2</van-radio>
</van-radio-group>
<van-search
 input-align="center"
  background="#4fc08d"
    v-model="value"
    show-action
    placeholder="请输入搜索关键词"
    @search="onSearch"
    @cancel="onCancel"
  />
<van-rate
:count="6"
 allow-half
  v-model="value"
  :size="25"
  color="#ffd21e"
  void-icon="star"
  void-color="#eee"
/>

```