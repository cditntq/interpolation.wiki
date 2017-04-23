# 获取信息  
## 接口描述  
此接口用于初次录入个人信息的的求职者获取验证码的接口地址

    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: jobSeekerInfo/getMessageAfterValidatePhoneNumber.action?phoneNumber=15123247202
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称        | 类型   | 是否必须 | 字段描述  |
| :---------- | :--- | :--- | :---- |
| phoneNumber | Long | 是    | 求职者电话 |


### 示例代码
```json
	http://localhost:8080/ntq/jobSeekerInfo/getMessageAfterValidatePhoneNumber.action?phoneNumber=15123247202
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                  |
| :------ | :------ | :--- | :------------------------------------ |
| success | boolean | 是    | 是否发送成功 true-成功(短信发送成功) false-失败(发送失败) |
| message | String  | 是    | 响应中文信息                                |
| code    | int     | 是    | 响应码                                   |
| data    | List    | 否    | 响应的值:该处为null                          |

### 示例代码
```json
    // 
    // 例如： http://localhost:8080/ntq/jobSeekerInfo/getMessageAfterValidatePhoneNumber.action?phoneNumber=15123247202
	{"success":true,"code":4000,"message":"短信发送成功","data":null}

 
```
