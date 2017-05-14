# 获取信息  
## 接口描述

## 此接口为求职者职位编号查询职位信息

    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: /jobSeekerInfo/getCompanyPositionInfoById.action?positionId=1
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称       | 类型   | 是否必须 | 字段描述 |
| :--------- | :--- | :--- | :--- |
| positionId | Long | 是    | 职位id |


### 示例代码
```json
//http://localhost:8080/ntq/jobSeekerInfo/getCompanyPositionInfoById.action?positionId=1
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

| 字段名称                 | 类型         | 是否必须 | 字段描述                                     |
| :------------------- | :--------- | :--- | :--------------------------------------- |
| id                   | long       | 是    | 职位id                                     |
| companyInfosId       | long       | 是    | 公司id                                     |
| positionNo           | long       | 是    | 职位编号                                     |
| positionName         | string     | 是    | 职位名称                                     |
| highSalary           | BigDecimal | 是    | 最高薪资                                     |
| lowSalary            | BigDecimal | 是    | 最低薪资                                     |
| positionType         | int        | 是    | 职位类型（职位类别.1-全职，2-兼职，3-实习）                |
| positionDesc         | string     | 是    | 职位描述                                     |
| qualificationsType   | int        | 是    | 学历条件                                     |
| positionRequirements | text       | 是    | 职位要求                                     |
| lowWorkingLife       | int        | 是    | 最低工作年限                                   |
| highWorkingLife      | int        | 是    | 最高工作年限                                   |
| workAddress          | string     | 是    | 工作地址                                     |
| isNewlyEstablished   | int        | 是    | 是否为创业公司。1-是，2-否                          |
| deadline             | date       | 是    | 有效期(职位有效期为内推圈发布职位的时间往后推两周)               |
| isDiscussPersonally  | int        | 是    | 是否面议（是否面议。1-是，2-否）                       |
| postionStatus        | int        | 是    | 职位状态（职位状态,1-待审核、2-已发布、3-拒绝发布、4-待下架、5-已下架） |
| publishTime          | date       | 是    | 发布时间                                     |
| remark          | string       | 是    | 备注                                   |


### 示例代码
```json
    // 
    // 例如：http://localhost:8080/ntq/jobSeekerInfo/getCompanyPositionInfoById.action?positionId=1
{
  "success": true,
  "code": 7001,
  "message": "查询成功",
  "data": {
    "id": 1,
    "companyInfosId": 1,
    "positionNo": 20170411000001,
    "positionName": "高级开发",
    "highSalary": 300,
    "lowSalary": 200,
    "positionType": 1,
    "qualificationsType": 1,
    "lowWorkingLife": 1,
    "highWorkingLife": 3,
    "workAddress": "天府新区xxx大道",
    "isValid": 1,
    "serverCreateDate": 1491894272290,
    "serverUpdateDate": 1491894272290,
    "deadline": null,
    "isDiscussPersonally": 1,
    "postionStatus": 1,
    "publishTime": null,
    "positionDesc": "职位信息",
    "positionRequirements": "具备xxx技能,从入门到放弃",
    "remark":"备注"
  }
}

 
```