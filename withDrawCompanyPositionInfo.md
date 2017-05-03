# 获取信息  
## 接口描述  
此接口用于已发布职位的企业下架已经发布过的职位

    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI:companyInfo/withDrawCompanyPositionInfo.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称        | 类型   | 是否必须 | 字段描述 |
| :---------- | :--- | :--- | :--- |
| positionId | Long | 是    | 职位编号 |
| message | string | 是    | 职位下架 |



### 示例代码
```json
	companyInfo/withDrawCompanyPositionInfo.action?positionId=1&message="下架"
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                  |
| :------ | :------ | :--- | :------------------------------------ |
| success | boolean | 是    | 是否发送成功 true-成功(发送给ntq下架请求成功) false-失败(下架请求失败) |
| message | String  | 是    | 响应中文信息()                                |
| code    | int     | 是    | 响应码                                   |
| data    | List    | 否    | 响应的值:该处为null                          |

### 示例代码
```json
    // 
    // 例如： http://localhost:8080/ntq/companyInfo/withDrawCompanyPositionInfo.action?positionId=1&message="下架"
{
  "success": true,
  "code": 3000,
  "message": "已将下架信息发送给内推圈请等待通知",
  "data": null
}
 
```
