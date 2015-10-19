## Version 1.6.2

* 修复1.6版本连接ABSensor异常、无法修改省电王异常，添加eddystone扫描及扫描模式和url、uid的修改

## Version 1.6.1

* 修复 version 1.6.0 无法修改省电王异常

## Version 1.6.0

* 新增支持修改配置省电王，修复setForegroundScanPeriod设置waitTime无效bug
* 如需修改省电王，需在清单文件中配置ABeaconUartService服务，具体见README

## Version 1.5.4

* 新增不同beacon即使相同UUID、major、minor也可同时扫描显示

## Version 1.5.3

* 适配小米等部分机型 解决1.5.1进入离开通知异常bug

## Version 1.5.2

* 修复部分bug

## Version 1.5.1

* 适配小米等部分机型

## Version 1.5.0

* 修复获取三轴加速计数值不正确bug

## Version 1.4.9

* 添加修改beacon校准功率measuredPower方法

## Version 1.4.8

* 添加Beacon.getPower()获取电量  注：仅支持固件版本2.1及以上的AprilBeacon 否则获取的数据将不准确

## Version 1.4.7

* 修复android 4.3以下使用isBluetoothEnable时crash的bug

## Version 1.4.6

* 解决俄语环境下小数点显示逗号问题 

## Version 1.4.5

* 添加sdk Log开关 通过设置AprilL.enableDebugLogging(boolean enable); 控制sdk log输出 TAG为AprilBrotherSDK

## Version 1.4.4

* 修复android5.0下部分bug

## Version 1.4.3

* 新增支持android5.0


## Version 1.4.2

* 在beaconManager中添加函数setMonitoringExpirationMill及setRangingExpirationMill用于设置判断beacon是否在region中的时间

## Version 1.4.1

* 添加对ABSensor401 传感器的支持

## Version 1.4.0

* 修复读取属性错误问题

## Version 1.3.9

* 添加proximity

## Version 1.3.8

* 修复部分bug

## Version 1.3.7

* 支持新固件2.1

## Version 1.3.6

* 支持修改名称为ABLight及ABSensor的AprilBeacon

## Version 1.3.5

* 添加修改beacon校验 需固件版本为2.0及以上的AprilBeacon

## Version 1.3.4

* 添加密码输入错误回调

## Version 1.3.3

* 修复password无法修改bug  以及密码输入错误后依旧有修改成功回调bug


## Version 1.3.2

* 优化password输入设置

## Version 1.3.1

* 修复修改uuid时匹配错误bug

## Version 1.3

* 添加修改密码及校验密码功能

## Version 1.2

* 优化修改参数功能  在修改完参数后实现自动重启

## Version 1.1

* 优化测距算法，扫描到beacon后可在Beacon类中获取距离值