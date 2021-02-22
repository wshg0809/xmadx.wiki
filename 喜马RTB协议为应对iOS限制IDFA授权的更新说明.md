喜马拉雅采用CAID方案作为IDFA的设备标识补充，同时会将用户对IDFA的授权状态通过RTB协议告知DSP，DSP自己决定使用IDFA或CAID来识别用户。

**生效日期：** 喜马拉雅客户端3月中版本开始支持

具体新增字段如下：

字段名称|字段解释
-------|---------
idfalimit|iOS设备用户限制IDFA情况：<br>0:未确定，开发者尚未请求用户许可; <br> 1:受限制，用户主动关闭了IDFA追踪，所有APP都无法获取到IDFA; <br> 2: 被拒绝，弹窗后用户选择关闭IDFA授权，喜马自己生成了一个idfa；<br> 3.授权，可以继续获取IDFA
caid|iOS设备 caid值，详情：http://docs.trackingio.com/CAID%E6%8E%A5%E5%85%A5%E8%AF%B4%E6%98%8E.html

详见RTB protobuf协议：[rtb_proto.proto](https://github.com/wshg0809/xmadx/blob/master/rtb_proto.proto)

![RTB协议更新字段](https://imagev2.xmcdn.com/storages/3c65-audiofreehighqps/1E/05/CMCoOSIECR6VAAHDSwCKT-UI.jpeg)