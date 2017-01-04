## 相关官方文档：[查询门店列表](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)和[获取地理位置接口](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)

## 实现功能
* 如果用户同意获取位置信息，获取其坐标，计算与各个门店之间的距离，并由近及远对门店排序
* 根据配送范围的多边形来判断用户当前是否在其内


## 使用方法
1. 在```index.php```中填写微信公众号```APPID```和```APPSECRET```，并编写页面代码
2. 在```location_list.js```改写（填写）如下内容：
  * AJAX请求门店列表的url，赋值给变量```sBusinessListAJAXUrl```
  * 指示配送范围的多边形顶点经度和纬度坐标，赋值给变量```aPolygonX```和```aPolygonY```
  * 在函数```getLocationSuccessCallback```中添加用户同意获取定位信息时后续代码
  * 在函数```getLocationFailCallback```中添加用户不同意获取定位信息时后续代码

  
## 门店请求说明
* AJAX请求返回的xhr.responseText是：[查询门店列表](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)接口返回值中```business_list```数组的json格式字符串。
* 微信的该接口默认每次查询20个门店，如果你的门店多于20个，应确保这里请求到所有门店组成的```business_list```


## 误差
### 微信[获取地理位置接口](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)误差（静止实测一例）  

电信4G、电信4G+GPS、联通WiFi、联通WiFi+GPS四种情况下误差相同，约为1.1km

**此误差将导致**：
  1. 判断距离不够准确
  2. 判断当前位置是否在指定多边形范围内时，靠近边界的当前位置有可能得出相反的结论

### 距离误差
计算距离时使用固定地球半径，默认值为6371
### 判断当前位置是否在指定多边形范围内的误差
忽略地球球面，以平面的方式来计算。如果多边形跨度很大则计算不准确。
### 腾讯地图API[反地址解析(经纬度到地名转换过程)](http://lbs.qq.com/javascript_v2/guide-service.html#link-four)接口误差  
无法获得预期的准确地名
