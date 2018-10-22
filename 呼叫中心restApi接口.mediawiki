=呼叫中心restApi接口=
==用户指引==
===请求地址===
====本地环境：http://localhost:xx/v0.1====
===web页面===
===异常处理===
*接口调失败统一返回格式
<pre>
HTTP/1.1 400 BadRequest
Content-Type: application/json
 
{
"code":"EDU/REQUIRE_ARGUMENT",
"message":"{error message}",
"request_id":"1234567",
"host_id":"{server identity}",
"server_time":"2015-06-30T14:17:21.275+0800"
}
</pre>
==错误code信息==
<pre>
{
CEDU/
INVALID_ARGUMENT 参数不正确
ACCOUNT_IS_NULL 账号不能为空
ACCOUNT_USED_BY_TEACHER 账号已被老师使用
ACCOUNT_UNREGISTER 账号未注册
PASSWORD_INVALID 密码不正确
LOGIN_EXPIRED  登入过期
RECORD_NOT_FOUND 记录不存在
VALIDATECODE_INVALID 验证码不正确
TELEPHONE_IS_NULL 手机号不为空
APPNAME_NOT_FOUND 租户名不存在
CODE_OVER_SUM  您发送验证码已达到今日最大次数，请明天再试
DIAL_FAIL 拨号失败
MOBILE_PHONE_INVALID 手机号不正确
CODE_INVALID 验证码不正确
SMS_SEND_FAIL 短信发送失败
FILENAME_INVALID 文件名不正确
DENTRY_ID_NOT_FOUND 图片不存在
READ_FILE_FAILURE 文件读取失败
FILE_NAME_ERROR 文件名错误

CODE_SENDING 短信验证码发送中，请稍后再发
FILE_MUST_LESS_EQUAL_2M 请上传小于2MB的文件

NEWPASSWORD_INVALID 密码格式错误
APPNAME_IS_NULL 租户不能为空
ENGLISH_NAME_INVALID 英文昵称不能为空
MOBILE_IS_NULL 手机号不能为空
MOBILE_USED_BY_TEACHER 手机号已被老师使用
MOBILE_UNREGISTER  手机号未注册
CODE_INVALID_OVER_5 操作过于频繁，请明天再试
CODE_INVALID_OVER_3 该验证码错误输入yan次数过多，可重新获取
--20180806
APP_NOT_EXIST 租户不存在
ACCOUNT_REGISTER_BY_OTHERS 账号已被注册
RECORD_EXISTED 记录已存在
TEACHER_TIME_CONFLICT 老师时间冲突
BEGIN_TIME_ERROR 开始时间错误
}
</pre>
==数据结构==

===USER 用户信息===
<pre>
{
"customer_id":"",--用户id
"company_id":"",--租户id
"wechat_id":"",--微信号
"nick_name":"",--昵称
"sex":"",--性别 1 男 0 女
"icode":"",--识别码
"photo":"",--客户头像(保存的是dentryId)
"telephone":"",--客户手机
"email":"",--邮箱


}
</pre>
==/api 接口==
===[GET]/blacklist?company_code={company_code}&telnum={telnum}&type={type}&offset={offset}&limit={limit}&count={count} 获取黑名单列表===
*请求类型 GET
*接口描述 获取黑名单列表
*请求内容
**company_code:所属企业,如果这里为system，表示为系统级的，不填代表所有
**type: 0呼入限制 1呼出限制 2都限制
**telnum:根据黑名单号码查询
**offset:表示返回数据的偏移量，如 offset=0
**limit: 表示返回数据的最大笔数 如limit=10
**count：表示返回数据是否包含总条数，语法为count=[false|true]，默认值为 false
*响应代码
**200 操作成功
*响应示例
<pre>
{    
"count":100,
"items":[         
            {								
                "autoid": "4", 								
                "type": "3", 	--0呼入限制 1呼出限制 2都限制
                "code": "0", 	--全局唯一标识
                "telnum": "13075878520", --限制号码
                "owner": "admin", 								
                "creator": "admin", --创建者
                "creatortime": "2018-10-19 15:30:14", 	--创建时间
                "lastmodifyer": "", 								
                "modifytime": "", 								
                "memo": "", 	--备忘录
                "iflock": "0", 								
                "company_code": "100088", --所属企业,如果这里为system，表示为系统级的
                "chanid": null	--所属渠道
            }, 								    
...     
] 
}
</pre>