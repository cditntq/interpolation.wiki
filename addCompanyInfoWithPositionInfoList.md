# 获取信息  
## 接口描述  
此接口用于未发布的公司初次录入公司信息以及相关的职位


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: companyInfo/addCompanyInfoWithPositionInfoList.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称                             | 类型                           | 是否必须 | 字段描述      |
| :------------------------------- | :--------------------------- | :--- | :-------- |
| companyInfo                      | CompanyInfos                 | 是    | 公司信息      |
| companyPositionInfosWithBlobList | CompanyPositionInfosWithBlob | 是    | 公司发布职位的集合 |

- CompanyInfos类性的字段

| 字段名称               | 类型     | 是否必须 | 字段描述                   |
| :----------------- | :----- | :--- | :--------------------- |
| id                 | long   | 否    | 公司id                   |
| companyName        | String | 是    | 公司名称                   |
| companyPhone       | long   | 是    | 公司联系电话                 |
| resumeMail         | String | 是    | 简历投递邮箱                 |
| contactWeixinId    | String | 是    | 联系人微信                  |
| recruitType        | int    | 是    | 招聘类型(招聘类型，1-内推，2-HR招聘) |
| companyType        | int    | 是    | 企业类型(1-民营，2-国企，3-外企)   |
| serverCreateDate   | date   | 否    | 创建时间                   |
| serverUpdateDate   | date   | 否    | 更新时间                   |
| isNewlyEstablished | int    | 是    | 是否为创业公司（是否为创业公司。1-是，2-否）               |
| financingType      | int    | 是    | 融资状况（融资情况.1-preA，2-A，3-A+，4-B，5-B+，6-无融资）                   |
| isValid            | int    | 否    | 是否有效(1-有效，2-无效)        |
| recruiterName      | String | 是    | 招聘人姓名                  |
| companySynopsis    | String | 是    | 公司简介                   |
| companyBenefit   | String | 是    | 公司福利                 |

- CompanyPositionInfosWithBlob类性的字段

| 字段名称                 | 类型         | 是否必须 | 字段描述                                     |
| :------------------- | :--------- | :--- | :--------------------------------------- |
| id                   | long       | 否    | 职位id                                     |
| companyInfosId       | long       | 是    | 公司id                                     |
| positionNo           | long       | 否    | 职位编号职位编号：年月日+00001 如：2017040100001       |
| positionName         | String     | 是    | 职位信息                                     |
| highSalary           | BigDecimal | 是    | 最高薪资                                     |
| lowSalary            | BigDecimal | 是    | 最低薪资)                                    |
| positionType         | int        | 是    | 职位类型（1-全职，2-兼职，3-实习）                     |
| qualificationsType   | int        | 是    | 学历条件（1-高中，2-大专，3-本科，4-硕士，5-博士，6-其他，7-不限） |
| positionDesc         | String     | 是    | 职位描述                                     |
| positionRequirements | String     | 是    | 职位要求                                     |
| lowWorkingLife       | Integer    | 是    | 最低工作年限                                   |
| highWorkingLife      | Integer    | 是    | 最高工作年限                                   |
| workAddress          | String     | 是    | 工作地点                                     |
| serverCreateDate     | date       | 否    | 创建时间                                     |
| serverUpdateDate     | date       | 否    | 更新时间                                     |
| deadline             | date       | 否    | 有效期                                      |
| isDiscussPersonally  | int        | 是    | 是否面议(1-是，2-否)                            |
| isValid              | int        | 否    | 是否有效(1-有效，2-无效)                          |
| postionStatus        | Long       | 是    | 职位状态（1-待审核、2-已发布、3-拒绝发布、4-待下架、5-已下架）     |
| publishTime          | date       | 否    | 发布时间                                     |



### 示例代码

```json
	{
        "companyInfo":{
        "id":6,
        "companyName":"测试公司名称11",
        "companyPhone":15123247202,
        "resumeMail":"247677858@qq.com",
        "contactWeixinId":"weChat",
        "recruitType":1,
        "companyType":1,
        "serverCreateDate":1491537753077,
        "serverUpdateDate":1491537753077,
        "isNewlyEstablished":1,
        "financingType":1,
        "isValid":1,
        "recruiterName":"杨爽",
        "companySynopsis":"简介",
       "companyBenefit":"公司福利"
       },
      "companyPositionInfosWithBlobList":[	{
    "id": "",
    "companyInfosId": "",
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
    "positionRequirements": "具备xxx技能,从入门到放弃"
}]
	
}
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                |
| :------ | :------ | :--- | :---------------------------------- |
| success | boolean | 是    | 请求是否成功 true-成功(允许跳转) false-失败(跳转失败) |
| message | String  | 是    | 响应中文信息                              |
| code    | int     | 是    | 响应码                                 |
| data    | List    | 否    | 响应的值:该处为null                        |

### 示例代码
```json
    // 
	{
        "success": true,
        "code": 4000,
        "message": "插入成功",
        "data": null
       }


 
```