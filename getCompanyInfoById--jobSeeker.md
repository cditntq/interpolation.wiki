# 获取信息  
## 接口描述

## 此接口为求职者根据公司编号查询公司信息

    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: /jobSeekerInfo/getCompanyInfoById.action?companyInfoId=1
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称          | 类型   | 是否必须 | 字段描述 |
| :------------ | :--- | :--- | :--- |
| companyInfoId | Long | 是    | 公司id |


### 示例代码
```json
	http://localhost:8080/jobSeekerInfo/ntqUser/getCompanyInfoById.action?companyInfoId=1
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                  |
| :------ | :------ | :--- | :------------------------------------ |
| success | boolean | 是    | 是否发送成功 true-成功(短信发送成功) false-失败(发送失败) |
| message | String  | 是    | 响应中文信息                                |
| code    | int     | 是    | 响应码                                   |
| data    | List    | 否    | 响应的返回数据                               |
- data的返回值

| 字段名称               | 类型     | 是否必须 | 字段描述                                |
| :----------------- | :----- | :--- | :---------------------------------- |
| id                 | long   | 是    | 公司id                                |
| companyName        | String | 是    | 公司名称                                |
| companyPhone       | long   | 是    | 公司电话                                |
| resumeMail         | string | 是    | 投递邮箱                                |
| contactWeixinId    | string | 是    | 联系人微信ID                             |
| recruitType        | string | 是    | 招聘类型，1-内推，2-HR招聘                    |
| recruiterName      | string | 是    | 招聘人姓名                               |
| companyType        | string | 是    | 企业类型，1-民营，2-国企，3-外企                 |
| isNewlyEstablished | int    | 是    | 是否为创业公司。1-是，2-否                     |
| financingType      | int    | 是    | 融资情况.1-preA，2-A，3-A+，4-B，5-B+，6-无融资 |
               |
| companySynopsis    | string    | 是    | 公司简介                  |
### 示例代码
```json
    // 
    // 例如： http://localhost:8080/ntq/jobSeekerInfo/getCompanyInfoById.action?companyInfoId=1
	{
  "success": true,
  "code": 7001,
  "message": "查询成功",
  "data": {
    "id": 1,
    "companyName": "新的测试",
    "companyPhone": 15123247202,
    "resumeMail": "247677858@qq.com",
    "contactWeixinId": "weChat",
    "recruitType": 1,
    "companyType": 1,
    "serverCreateDate": 1491894272290,
    "serverUpdateDate": 1491894272290,
    "isNewlyEstablished": 1,
    "financingType": 1,
    "isValid": 1,
    "recruiterName": "杨爽",
    "companySynopsis": "公司简介"
  }
}

 
```