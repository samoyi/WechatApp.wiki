## 相关官方文档：[查询门店列表](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)和[获取地理位置接口](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)

## 门店请求说明
* AJAX请求返回的xhr.responseText：[查询门店列表](https://mp.weixin.qq.com/wiki?id=mp1445241432&lang=zh_CN)接口返回值中```business_list```数组的json格式字符串。
* 微信的该接口默认每次查询20个门店，如果你的门店多于20个，应确保这里请求到所有门店组成的```business_list```

## 误差
### 定位误差（静止实测一例）
* 电信4G:
* 电信4G+GPS:
* 联通WiFi:
* 联通WiFi+GPS:   

**次误差将导致**：
  1. 判断距离不够准确
  2. 判断当前位置是否在指定多边形范围内时，靠近边界的当前位置有可能得出相反的结论

### 距离误差
计算距离是使用固定半径，默认值为6371
### 判断当前位置是否在指定多边形范围内的误差
忽略地球球面，以完全平面的方式来计算。如果多边形跨度很大则计算不准确