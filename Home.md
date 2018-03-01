长荣易100第三方接口文档
基本信息
日期
2017年11月11日11:30:18
编写人
谢秋明
正式地址
 
测试地址
http://yj.tifenbao.net/yeah100_svc_local/
测试账号
用户标识:test,秘钥:test
 
版本
日期
修改内容
V1.0
2017年11月11日11:31:39
接口初始定义
V1.1
2017年11月15日19:02:31
接口完善
 
 
 
 
 
 
 
 
 
 
 
 
 
接口规则：
接口地址上拼接参数：key=timestamp=&sign=
key：由长荣提供，
appSecret：由长荣提供，
timestamp：时间戳(精确到秒)
sign:签名（下面有签名规则）
 
 
接口签名规则
1. 按顺序拼接字符串：key+appSecret+timestamp+outputStr
2. 把第一步得到的字符串进行MD5加密,再把加密参数变为小写
JAVA代码事例：
/**
	 * 签名
	 * @param key 第三方平台凭证
	 * @param appSecret 第三方平台接口秘钥
	 * @param timptrap 时间戳（精确到秒）
	 * @param outputStr 传入的JSON字符串
	 * @return
	 */
	public static String sign(String key,String appSecret,String timestamp,String outputStr){
		//使用MD5加密
		return stringMD5(key+appSecret+timestamp+outputStr);
	}
 
 
 
接口内容


识别试卷接口：
接口地址
third/api/core/r_paper/nologin?key=timestamp=&sign=
提交方式
POST
版本
V1.0
接口描述
平台初始化
传入参数（JSON字符串）
字段
是否必填
类型
校验规则
描述
examination_id
是
Varchar(32)
 
考试ID
imgs
是
数组
 
图片




















返回参数
字段
类型
描述
resultCode
Varchar(32)
判断接口状态返回值
000000I：接口调用成功
000001E：入参错误
500007E：识别异常
999999E：系统异常



以下字段只有在resultCode=000000I时才返回
record_code
Varchar(32)
识别状态判断返回值
SUCCESS：识别成功
F1	没有找到第一个定位块
F2	没有找到4个符合条件的定位块
F3	左上角是白纸，没有找到黑色定位块
F4	图片是白纸，没有找到黑色定位块

F6	答卷二维码和当前考试不匹配
F7	页码无法识别
E9	识别系统异常

当返回值补位SUCCESS时，rotate，record_data字段不会出现


record_data
JSON
识别数据
score_field
数组
填写答案识别区域
示例：
 "score_field":[
                   
                    [
                        "44",//题目编号，和题型接口的q_index字段相匹配
                        "BC"//答案
                    ],
                    [
                        "49",//题目编号
                        4.5//答案
                    ]
                ]


id_handwirtten
Varchar(11)
学号手写区域识别结果
id_mark
Varchar(11)
学号填涂区域识别结果
page_type
Varchar(11)
页面类型："RECORD"=正常识别页面
“NO_RECORD”=不识别的页面
当该值为NO_RECORD时，record_data不返回
page_no
int(2)
页码
rotate
int(3)
旋转角度，值：90,180,270
img


入参时的 图片地址
传入参数示例：
{
	"examination_id": "8a9a572261d00b680161d0a5fbe40025",
	"imgs": ["http://oss-answer-picture.oss-cn-shenzhen.aliyuncs.com/8a9a572261d00b680161d0a5fbe40025/img20180209_16593265_1518166780000.jpg?x-oss-process=image/rotate,0"]
}


正确返回值示例：
{
    "resultCode": "000000I",
    "data": [
        {
            "record_data": {
                "score_field": [
                   
                    [
                        "44",
                        "BC"
                    ],
                    [
                        "49",
                        4.5
                    ]
                ],
                "id_handwirtten": "1102209305",
                "id_mark": "1102203305",
                "page_type": "RECORD",
                "page_no": 1
            },
            "record_code": "SUCCESS",
            "rotate": 0,
            "img": "http://oss-answer-picture.oss-cn-shenzhen.aliyuncs.com/8a9a572261d00b680161d0a5fbe40025/img20180209_16593265_1518166780000.jpg?x-oss-process=image/rotate,0"
        }
    ]
}


接口示例：













查看题型设置接口：
接口地址
third/api/core/g_topic/nologin?key=timestamp=&sign=
提交方式
POST
版本
V1.0
接口描述
平台初始化
传入参数（JSON字符串）
字段
是否必填
类型
校验规则
描述
examination_id
是
Varchar(32)
 
考试ID






























返回参数
字段
类型
描述
resultCode
Varchar(32)
判断接口状态返回值
000000I：接口调用成功
999999E：系统异常



以下字段只有在resultCode=000000I时才返回
resultData
数组
查询数据
q_index
Varchar(11)
题型编号
question_instruction
Varchar(11)
大题题号
custom_sequence
Varchar(11)
小题题号
question_type
Varchar(11)
题型
question_score
int(11)
题目总分












传入参数示例：
{"examination_id":"8a9a572261d00b680161d0a5fbe40025"}


正确返回值示例：
{
    "resultData": [
        {
            "q_index": 1,
            "question_instruction": "42",
            "custom_sequence": "",
            "question_type": "选做题",
            "question_score": 0
        } 
    ],
    "resultCode": "000000I"
}



接口示例：



