# 一、喜马DSP素材审核流程：

1、广告主信息录入和查询：

喜马离线录入所有广告主信息->DSP查询广告主信息

示例：喜马离线录入DSP-A相关的广告主X，生成广告主ID（1234）；DSP-A通过查询广告主API查询到该ID。

2、物料上传与审核：

DSP上传待投放物料->喜马审核->DSP查询物料审核结果

示例：DSP-A依据刊例通过物料上传接口上传素材（需携带上述广告主ID（1234）和创意素材id：abcd），待喜马侧审核后，DSP-A可通过审核状态查询接口查询审核状态和意见。

3、实时回复审核通过的物料：

回复审核通过的物料给喜马ADX->ADX验证回复的物料是否已审核通过->投放成功

示例：在实时请求DSP-A时，DSP-A回复喜马ADX创意素材ID（abcd）和对应广告主id（1234），喜马ADX判断对应创意素材是否免审或审核通过，只有审核通过后，方可参与竞价，进行投放。

# 二、文档使用说明：

1、本文档包含广告主信息查询、创意素材上传、修改和审核状态查询接口。

2、仅审核通过的创意素材才可以进行投放。

3、创意素材规范见喜马刊例。

# 三、接口通用定义：

## 1、API域名：

1）测试环境： http://adx.test.ximalaya.com/ad-exchange-external-web/

2）线上环境：http://adx.ximalaya.com/ ad-exchange-external-web/

## 2、**API请求：**

HTTP Method：

POST请求

HTTP Header ：

Content-Type：application/json;charset=utf-8

sign：具体生成规则见第4条

## 3、**API通用参数：**

| 参数名称  | 参数类型 | 是否必填 | 参数描述           |
| ----- | ---- | ---- | -------------- |
| dspId | int  | Y    | dsp唯一标识，由喜马侧提供 |

1）请求示例：

```json
{
	"dspId": 10000
}
```

注：data内容取决于具体api

## 4、sign生成规则：

1）sign 生成规则如下：

sign = base64(dspId + time + secret)，参数之间使用逗号隔开。

time：为当前时间戳（精确到秒），这个值会和接收到请求时的服务器时间戳值偏差（正负），超过 1800 秒（30 分钟）时，请求会被忽略。需要重新生成 sign。

2）secret 生成规则如下：

secret = md5(dspId + token + time)。

其中，dspId 和 token 是 secret 生成的重要信息，由喜马拉雅侧提供。

示例：

若：

dspId=10000;

token="adajhgrrwe";

time=1603162424863;

则：

secret="a8840702f1ae222a0fafc3b7647532d2";

sign="MTAwMDAsMTYwMzE2MjQyNDg2MyxhODg0MDcwMmYxYWUyMjJhMGZhZmMzYjc2NDc1MzJkMg==";

# 四、接口定义：

## 1、广告主相关API：

### a、查询广告主信息接口：（advertiser/getInfo）

1）请求字段：

| 参数名称    | 参数类型   | 是否必填 | 参数描述                        |
| ------- | ------ | ---- | --------------------------- |
| keyword | string | N    | 匹配时所需的广告主名称关键字，不填则返回全部广告主信息 |

2）返回字段：

| 参数名称      | 参数类型     | 是否必填 | 参数描述                    |
| --------- | -------- | ---- | ----------------------- |
| retCode   | int      | Y    | 返回码                     |
| errorCode | int      | 见描述  | 需要时返回，成功时不返回，失败返回具体错误码。 |
| errorMsg  | string   | 见描述  | 需要时返回，成功时不返回，失败返回错误具体描述 |
| retData   | Object[] | Y    | 返回内容                    |

retData内容详细：

| 参数名称           | 参数类型   | 是否必填 | 参数描述    |
| -------------- | ------ | ---- | ------- |
| advertiserId   | string | Y    | 广告主唯一标识 |
| advertiserName | string | Y    | 广告主详细名称 |

3）请求示例：

```json
{
	"keyword":"浙江天猫技术有限公司"
}
```

4）返回示例：

成功：

```json
{
	"retCode": 200,
	"retData": [{
		"advertiserId": "1234",
        "advertiserName":"浙江天猫技术有限公司"
	}]
}
```

失败：

```json
{
	"retCode": 201,
	"errorCode": 1002,
	"errorMsg": "参数格式错误"
}
```

## 2、物料审核相关API：

### a、上传接口：（dspMaterial/create）

1）请求字段：

| 参数名称 | 参数类型     | 参数描述  |
| ---- | -------- | ----- |
| data | Object[] | 最多10个 |

data内容详细：

| 参数名称               | 参数类型     | 是否必填 | 参数描述                                       |
| ------------------ | -------- | ---- | ------------------------------------------ |
| dspOrderId         | string   | Y    | 广告创意素材id，dsp需保证该id在dsp侧的唯一性                |
| advertiserId       | string   | Y    | 广告主id                                      |
| positionId         | int      | Y    | 投放广告位id，广告位映射见资源映射表                        |
| styleId            | int      | Y    | 投放样式id，样式映射表见样式映射表                         |
| targetingUrl       | string   | Y    | 落地页地址，支持的宏替换见附表3                           |
| dpUrl              | string   | N    | deeplink地址或universal link地址，喜马侧优先选择实时回复地址。 |
| exposureMonitorUrl | string[] | N    | 曝光监测地址，喜马侧优先选择实时回复地址。                      |
| clickMonitorUrl    | string[] | N    | 点击监测地址，喜马侧优先选择实时回复地址。                      |
| adContent          | Object   | Y    | 创意素材内容，包括视频、图片、文本等。                        |

adContent内容详细：

| 参数名称   | 参数类型           | 是否必填 | 参数描述                                                       |
| ------ | -------------- | ---- | ---------------------------------------------------------- |
| videos | Video Object[] | Y    | 视频素材对象数组，某些广告位需要支持多组视频，若不需要视频素材，数组大小为0（序列化后json字符数小于60000） |
| images | Image Object[] | Y    | 图片素材对象数组，某些广告位需要支持多组图片，若不需要图片素材，数组大小为0（序列化后json字符数小于60000） |
| texts  | Text Object[]  | Y    | 文字素材对象数组，某些广告位需要支持多组文字，若不需要文字素材，数组大小为0（序列化后json字符数小于60000） |
| sounds | Sound Object[] | Y    | 声音素材对象数组，某些广告位需要支持多组声音，若不需要声音素材，数组大小为0（序列化后json字符数小于60000） |

Video内容详细：

| 参数名称     | 参数类型         | 是否必填 | 参数描述                     |
| -------- | ------------ | ---- | ------------------------ |
| videoKey | string       | Y    | 此组视频素材唯一标识，eg：videoCover |
| urls     | Url Object[] | Y    | 不同尺寸视频素材Url组             |

Image内容详细：

| 参数名称     | 参数类型         | 是否必填 | 参数描述                |
| -------- | ------------ | ---- | ------------------- |
| imageKey | string       | Y    | 此组图片素材唯一标识，eg：cover |
| urls     | Url Object[] | Y    | 不同尺寸图片素材Url组        |

Text内容详细：

| 参数名称    | 参数类型   | 是否必填 | 参数描述               |
| ------- | ------ | ---- | ------------------ |
| textKey | string | Y    | 此组文字素材唯一标识，eg：name |
| content | string | Y    | 具体的文字内容            |

Sound内容详细：

| 参数名称     | 参数类型   | 是否必填 | 参数描述                   |
| -------- | ------ | ---- | ---------------------- |
| soundKey | string | Y    | 此组声音素材唯一标识，eg：soundUrl |
| url      | string | Y    | 声音素材Url                |

Url内容详细：

| 参数名称         | 参数类型   | 是否必填 | 参数描述               |
| ------------ | ------ | ---- | ------------------ |
| materialSize | string | Y    | 素材尺寸大小，eg：1280*720 |
| url          | string | Y    | 素材url              |

PS：以上素材内容中key（videoKey、imageKey等），见附表4或与喜马技术人员对接。

2）返回字段：

| 参数名称    | 参数类型     | 是否必填 | 参数描述 |
| ------- | -------- | ---- | ---- |
| retCode | int      | Y    | 返回码  |
| retData | Object[] | Y    | 返回内容 |

retData内容详细：

| 参数名称       | 参数类型   | 是否必填 | 参数描述                    |
| ---------- | ------ | ---- | ----------------------- |
| dspOrderId | string | Y    | 广告创意素材id，对应请求           |
| errorCode  | int    | 见描述  | 需要时返回，成功时不返回，失败返回具体错误码。 |
| errorMsg   | string | 见描述  | 需要时返回，成功时不返回，失败返回错误具体描述 |

 3）请求示例：

a、开机全屏视频：

```json
{
	"data": [{
		"dspOrderId": "qwertyuiopasdfghjkl",
		"advertiserId":"1234",
		"positionId": 1,
		"styleId": 109,
		"targetingUrl": "http://www.baidu.com",
		"dpUrl": "",
		"exposureMonitorUrl": [
			"http://monitor.ximalaya.com/monitor1",
			"http://monitor.ximalaya.com/monitor2"
		],
		"clickMonitorUrl": [
			"http://click.ximalaya.com/click1"
		],
		"adContent": {
			"videos": [{
				"videoKey": "videoCover",
				"urls": [{
						"materialSize": "640*1136",
						"url": "http://cdn.ximalaya.com/video1.mp4"
					},
					{
						"materialSize": "640*1384",
						"url": "http://cdn.ximalaya.com/video2.mp4"
					},
					{
						"materialSize": "750*1000",
						"url": "http://cdn.ximalaya.com/video3.mp4"
					}
				]
			}],
			"images": [{
				"imageKey": "cover",
				"urls": [{
						"materialSize": "1242*2208",
						"url": "http://cdn.ximalaya.com/pic1.jpg"
					},
					{
						"materialSize": "1242*2689",
						"url": "http://cdn.ximalaya.com/pic2.jpg"
					},
					{
						"materialSize": "1536*2048",
						"url": "http://cdn.ximalaya.com/pic3.jpg"
					}
				]
			}],
			"texts": [],
			"sounds": []
		}
	}]
}
```

b、评论页视频广告：

```json
{
    "data": [
        {
            "dspOrderId": "qwertyuiopasdfghjkl",
            "positionId": 123,
            "styleId": 12343,
            "targetingUrl": "http://www.baidu.com",
            "dpUrl": "",
            "exposureMonitorUrl": [
                "http://monitor.ximalaya.com/monitor1",
                "http://monitor.ximalaya.com/monitor2"
            ],
            "clickMonitorUrl": [
                "http://click.ximalaya.com/click1"
            ],
            "adContent": {
                "videos": [
                    {
                        "videoKey": "videoUrl",
                        "urls": [
                            {
                                "materialSize": "640*360",
                                "url": "http://cdn.ximalaya.com/video1.mp4"
                            }
                        ]
                    }
                ],
                "images": [
                    {
                        "imageKey": "cover",
                        "urls": [
                            {
                                "materialSize": "1280*720",
                                "url": "http://cdn.ximalaya.com/pic1.jpg"
                            }
                        ]
                    },
                    {
                        "imageKey": "providerAvatar",
                        "urls": [
                            {
                                "materialSize": "108*108",
                                "url": "http://cdn.ximalaya.com/pic2.jpg"
                            }
                        ]
                    }
                ],
                "texts": [
                    {
                        "textKey": "name",
                        "content": "评论视频广告"
                    },
                    {
                        "textKey": "description",
                        "content": "这是一个评论视频广告"
                    },
                    {
                        "textKey": "providerName",
                        "content": "喜马拉雅"
                    },
                    {
                        "textKey": "actionButtonText",
                        "content": "立即查看"
                    }
                ],
                "sounds": []
            }
        }
    ]
}
```

4）返回示例：

成功：

```json
{
	"retCode": 200,
	"retData": [{
		"dspOrderId": "qwertyuiopasdfghjkl"
	}]
}
```

失败：

```json
{
	"retCode": 201,
	"retData": [{
		"dspOrderId": "qwertyuiopasdfghjkl",
		"errorCode": 1002,
		"errorMsg": "参数格式错误"
	}]
}
```

### b、修改接口：（dspMaterial/update）

1）请求字段：

| 参数名称 | 参数类型     | 参数描述  |
| ---- | -------- | ----- |
| data | Object[] | 最多10个 |

data内容详细：

| 参数名称               | 参数类型     | 是否必填 | 参数描述                                       |
| ------------------ | -------- | ---- | ------------------------------------------ |
| dspOrderId         | string   | Y    | 需要修改的广告创意素材id                              |
| targetingUrl       | string   | N    | 落地页地址，支持的宏替换见附表                            |
| dpUrl              | string   | N    | deeplink地址或universal link地址，喜马侧优先选择实时回复地址。 |
| exposureMonitorUrl | string[] | N    | 曝光监测地址，喜马侧优先选择实时回复地址。                      |
| clickMonitorUrl    | string[] | N    | 点击监测地址，喜马侧优先选择实时回复地址。                      |
| adContent          | Object   | N    | 创意素材内容，包括视频、图片、文本等。                        |

PS：修改接口可以只传需要修改的字段。

2）返回字段：

| 参数名称    | 参数类型     | 是否必填 | 参数描述 |
| ------- | -------- | ---- | ---- |
| retCode | int      | Y    | 返回码  |
| retData | Object[] | Y    | 返回内容 |

retData内容详细：

| 参数名称       | 参数类型   | 是否必填 | 参数描述                    |
| ---------- | ------ | ---- | ----------------------- |
| dspOrderId | string | Y    | 广告创意素材id，对应请求           |
| errorCode  | int    | 见描述  | 需要时返回，成功时不返回，失败返回具体错误码。 |
| errorMsg   | string | 见描述  | 需要时返回，成功时不返回，失败返回错误具体描述 |

 3）请求示例：

开机全屏视频：

```json
{
	"data": [{
		"dspOrderId": "qwertyuiopasdfghjkl",
		"adContent": {
			"videos": [{
				"videoKey": "videoCover",
				"urls": [{
					"materialSize": "640*1136",
					"url": "http://cdn.ximalaya.com/videoUpdate.mp4"
				}]
			}],
			"images": [{
				"imageKey": "cover",
				"urls": [{
					"materialSize": "1242*2208",
					"url": "http://cdn.ximalaya.com/picUpdate.jpg"
				}]
			}],
			"texts": [],
			"sounds": []
		}
	}]
}
```

4）返回示例：

成功：

```json
{
	"retCode": 200,
	"retData": [{
		"dspOrderId": "qwertyuiopasdfghjkl"
	}]
}
```

失败：

```json
{
	"retCode": 201,
	"retData": [{
		"dspOrderId": "qwertyuiopasdfghjkl",
		"errorCode": 1002,
		"errorMsg": "参数格式错误"
	}]
}
```

### c、查询审核状态接口：（dspMaterial/list）

1）请求字段：

| 参数名称 | 参数类型     | 参数描述  |
| ---- | -------- | ----- |
| data | Object[] | 最多10个 |

data内容详细：

| 参数名称       | 参数类型   | 是否必填 | 参数描述          |
| ---------- | ------ | ---- | ------------- |
| dspOrderId | string | Y    | 需要查询的广告创意素材id |

2）返回字段：

| 参数名称    | 参数类型     | 是否必填 | 参数描述 |
| ------- | -------- | ---- | ---- |
| retCode | int      | Y    | 返回码  |
| retData | Object[] | Y    | 返回内容 |

retData内容详细：

| 参数名称               | 参数类型     | 是否必填 | 参数描述                               |
| ------------------ | -------- | ---- | ---------------------------------- |
| dspOrderId         | string   | Y    | 需要修改的广告创意素材id                      |
| positionId         | int      | Y    | 投放广告位id，广告位映射见资源映射表                |
| styleId            | int      | Y    | 投放样式id，样式映射表见样式映射表                 |
| targetingUrl       | string   | Y    | 落地页地址                              |
| dpUrl              | string   | N    | deeplink地址或universal link地址        |
| exposureMonitorUrl | string[] | N    | 曝光监测地址                             |
| clickMonitorUrl    | string[] | N    | 点击监测地址                             |
| adContent          | Object   | Y    | 创意素材内容，包括视频、图片、文本等。                |
| status             | int      | Y    | 审核状态（1：审核通过 2：审核未通过，3：待审核，4：创意不存在） |
| checkInfo          | string   | N    | 审核意见                               |

3）请求示例：

```json
{
	"data": [{
		"dspOrderId": "qwertyuiopasdfghjkl"
	}]
}
```

4）返回示例：

全屏开机视频：

```json
{
	"data": [{
		"dspOrderId": "qwertyuiopasdfghjkl",
		"positionId": 1,
		"styleId": 109,
		"targetingUrl": "http://www.baidu.com",
		"dpUrl": "",
		"exposureMonitorUrl": [
			"http://monitor.ximalaya.com/monitor1",
			"http://monitor.ximalaya.com/monitor2"
		],
		"clickMonitorUrl": [
			"http://click.ximalaya.com/click1"
		],
		"adContent": {
			"videos": [{
				"videoKey": "videoCover",
				"urls": [{
						"materialSize": "640*1136",
						"url": "http://cdn.ximalaya.com/video1.mp4"
					},
					{
						"materialSize": "640*1384",
						"url": "http://cdn.ximalaya.com/video2.mp4"
					},
					{
						"materialSize": "750*1000",
						"url": "http://cdn.ximalaya.com/video3.mp4"
					}
				]
			}],
			"images": [{
				"imageKey": "cover",
				"urls": [{
						"materialSize": "1242*2208",
						"url": "http://cdn.ximalaya.com/pic1.jpg"
					},
					{
						"materialSize": "1242*2689",
						"url": "http://cdn.ximalaya.com/pic2.jpg"
					},
					{
						"materialSize": "1536*2048",
						"url": "http://cdn.ximalaya.com/pic3.jpg"
					}
				]
			}],
			"texts": [],
			"sounds": []
		},
		"status": 1
	}]
}
```

# 五、返回状态码：

## 1、retCode列表：

| 状态码 | 说明                  |
| --- | ------------------- |
| 100 | 系统内部错误，请稍后再试        |
| 101 | dspId、time或者sig验证失败 |
| 200 | 全部执行成功              |
| 201 | 全部执行失败              |
| 202 | 部分执行成功              |

## 2、errorCode列表：

| 状态码  | 说明          |
| ---- | ----------- |
| 1000 | 必须的参数没有传入   |
| 1001 | 参数类型错误      |
| 1002 | 参数格式错误      |
| 1301 | 广告位未对接      |
| 1302 | 广告位对应的样式未对接 |

# 六、附表：

## 1、部分资源映射表：

| 广告位ID | 广告位名称         |
| ----- | ------------- |
| 0     | 贴片广告          |
| 1     | 开机广告          |
| 6     | 二级分类原生广告      |
| 17    | 分类推荐页底部banner |
| 18    | 分类目录页banner   |
| 28    | 首页大图广告        |
| 66    | 焦点图           |
| 70    | 播放页大图广告       |
| 109   | 泡泡条广告         |

## 2、部分样式映射表：

| 样式ID  | 样式名称          | 对应广告位 |
| ----- | ------------- | ----- |
| 104   | 非全屏静态图3秒      | 开机    |
| 105   | 全屏动态GIF4秒     | 开机    |
| 106   | 非全屏动态GIF4秒    | 开机    |
| 109   | 全屏视频5秒        | 开机    |
| 110   | 非全屏视频5秒（有背景图） | 开机    |
| 125   | 非全屏静态图4秒带动态浮层 | 开机    |
| 129   | 开机长图          | 开机    |
| 134   | 全屏静态图3秒       | 开机    |
| 2807  | FEED广告        | 首页大图  |
| 2816  | 大图样式          | 首页大图  |
| 2817  | 三组图样式         | 首页大图  |
| 2819  | 背景板           | 首页大图  |
| 10928 | 泡泡条           | 泡泡条广告 |
| 3     | 海报广告          | 无声贴片  |
| 61    | 视频大图（含泡泡条）    | 有声贴片  |
| 62    | 纯音贴           | 有声贴片  |
| 16    | 通栏贴片          | 无声贴片  |
| 20    | 通栏GIF         | 无声贴片  |
| 21    | 通栏弹幕          | 无声贴片  |
| 22    | 通栏弹幕GIF       | 无声贴片  |

## 3、喜马侧支持的宏替换：

| 宏含义                    | 宏名称                         | 规范与取值                                                 |
| ---------------------- | --------------------------- | ----------------------------------------------------- |
| 操作系统                   | __OS__                      | 1位数字,取0~3。0：表示Android1：表示iOS2：表示Windows Phone3：表示其他   |
| IP地址                   | __IP__                      | 投放系统服务器观察到的用户远程IP                                     |
| IDFA（iOS设备ID）          | __IDFA__                    | IDFA原始值。32位十六进制数字+4位连接符"-"。iOS6及以上使用                  |
| IMEI（Android设备ID）      | __IMEI__                    | 15位IMEI取MD5摘要                                         |
| AndroidID（Android设备ID) | __ANDROIDID____ANDROIDID1__ | ANDROIDID：AndroidID取MD5摘要ANDROIDID1：AndroidID原始值      |
| OAID(Android 设备ID)     | __OAID__                    | OAID：开放匿名ID，由安卓系 统升级衍生的ID                             |
| MAC地址（设备硬件地址）          | __MAC1____MAC__             | MAC1：保留分隔符”:”的大写MAC地址取MD5摘要MAC：去除分隔符”:”的大写MAC地址取MD5摘要 |
| DUID（WindowsPhone设备ID） | __DUID__                    | Windows Phone DUID取MD5摘要                              |
| APP名称                  | __APP__                     | 如果是中文，会使用UTF-8编码并进行URL encode(百分号转码)                  |
| 时间戳                    | __TS__                      | 精确到毫秒级，例如：1589168735000                               |

## 4、各资源位样式对应刊例key值：

| 资源位名称 | 资源位样式类型 | 资源位样式    | 对应key值                                                                                                                                                |
| ----- | ------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 开机大图  | 静态图     | 非全屏静态图3秒 | 只包含一个key，1、静态图主图：imageKey：cover                                                                                                                       |
|       |         | 全屏静态图3秒  |                                                                                                                                                       |
|       | gif     | 非全屏gif4秒 | 包含两个key，1、gif主图：imageKey：dynamicCover2、静态备胎图：imageKey：cover                                                                                           |
|       |         | 全屏gif4秒  |                                                                                                                                                       |
|       | 视频      | 非全屏视频5秒  | 包含两个key，1、视频主图：videoKey：videoCover2、静态备胎图：imageKey：cover                                                                                              |
|       |         | 全屏视频5秒   |                                                                                                                                                       |
|       | 联合霸屏    | 联合霸屏     | 包含五个key：1、开机视频主图：videoKey：videoCover2、开机静态备胎图：imageKey：cover3、巨幕视频主图：videoKey：giantVideoCover4、巨幕静态备胎图：imageKey：giantCover5、巨幕定帧图：imageKey：frameCover |

