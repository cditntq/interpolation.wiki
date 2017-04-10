# 获取信息  
## 接口描述  
此接口用于已发布的企业登录到详情页面的验证  


## 接口地址
    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: companyInfo/addCompanyInfoWithPositionInfoList.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称     | 类型           | 是否必须  | 字段描述               |
| :---------- | :------------  | :------- | :--------------------- |
| companyInfo | CompanyInfos        | 是       | 公司信息    |
| companyPositionInfosWithBlobList  | CompanyPositionInfosWithBlobList           | 是      | 公司发布职位的集合 |

- CompanyInfos类性的字段

| 字段名称     | 类型           | 是否必须  | 字段描述               |
| :---------- | :------------  | :------- | :--------------------- |
| id | long        | 否     | 公司信息    |
| companyName  | String         | 是      | 公司名称 |
| companyPhone  | long         | 是      | 公司联系电话|
| resumeMail  | String         | 是      | 简历投递邮箱|
| contactWeixinId  | String         | 是      | 联系人微信|
| recruitType  | int         | 是      | 招聘类型|
| companyType  | int         | 是      | 企业类型|
| serverCreateDate  | date         | 否      | 创建时间|
| serverUpdateDate  | date         | 否      | 更新时间|
| isNewlyEstablished  | int         | 是      | 是否为创业公司|
| financingType  | int         | 是      | 融资状况|
| isValid  | int         | 否      | 是否有效|
| recruiterName  | String         | 是      | 招聘人姓名|
| companySynopsis  | String         | 是      | 公司简介|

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
        "companySynopsis":null
       },
      "companyPositionInfoList":[{"positionDesc":"test"}]
	
}
```
___
### 响应参数
| 字段名称      | 类型           | 是否必须  | 字段描述               |
| :----------  | :------------  | :------- | :--------------------- |
| success      | boolean        | 是       | 请求是否成功 true-成功(允许跳转) false-失败(跳转失败)   |
| message      | String         | 是       | 响应中文信息            |
| code      | int            | 是       | 响应码                 |
| data         | List           | 否        | 响应的值:该处为null |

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
