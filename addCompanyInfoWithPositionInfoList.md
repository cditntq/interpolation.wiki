# 获取信息  
## 接口描述  
此接口用于已注册公司发布相关的职位

## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: companyPositionInfo/addCompanyPositionInfo.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称                             | 类型                           | 是否必须 | 字段描述      |
| :------------------------------- | :--------------------------- | :--- | :-------- |
| companyPositionInfosWithBLOBs | CompanyPositionInfosWithBLOBs | 是    | 公司发布职位 |



- CompanyPositionInfosWithBLOBs类性的字段

| 字段名称                 | 类型         | 是否必须 | 字段描述                                     |
| :------------------- | :--------- | :--- | :--------------------------------------- |
| id                   | long       | 否    | 职位id                                     |
| companyInfosId       | long       | 是    | 公司id                                     |
| positionNo           | long       | 是    | 职位编号职位编号：年月日+00001 如：2017040100001       |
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
//http://localhost:8080/ntq/companyPositionInfo/addCompanyPositionInfo.action
	{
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
}
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                |
| :------ | :------ | :--- | :---------------------------------- |
| success | boolean | 是    | 请求是否成功 true-成功(允许刷新list) false-失败 |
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