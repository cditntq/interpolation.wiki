# 获取信息  
## 接口描述  
此接口用于内推圈审核的时候查看职位的list


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI:ntqUser/queryCompanyPositionInfoVoListByCondition.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称 | 类型   | 是否必须 | 字段描述 |
| :--- | :--- | :--- | :--- |
| page | Page | 是    | 分页查询 |

- Page类属性字段

| 字段名称     | 类型   | 是否必须 | 字段描述            |
| :------- | :--- | :--- | :-------------- |
| pageNo   | long | 是    | 页码(默认是第一页)      |
| pageSize | long | 是    | 每页显示的记录数(默认 15) |
| params   | map  | 是    | 封装请求参数          |

- params类性的字段

| 字段名称          | 类型     | 是否必须 | 字段描述                                     |
| :------------ | :----- | :--- | :--------------------------------------- |
| postionStatus | int    | 否    | 职位状态（ 职位状态,1-待审核、2-已发布、3-拒绝发布、4-待下架、5-已下架） |
| publishTime   | date   | 否    | 发布时间     |

| serverCreateDate   | date   | 否    | 创建时间  |
| positionName  | String | 否    | 职位名称                                     |
| companyName  | String | 否    | 公司名称                                     |




### 示例代码

```json
  {
      "pageNo": 1,
      "pageSize": 15,
      "params": {
       "positionName": "高级java"
       "publishTime":"",
       "postionStatus":1
      }

  }
```
___
### 响应的重要参数
| 字段名称        | 类型      | 是否必须 | 字段描述                    |
| :---------- | :------ | :--- | :---------------------- |
| pageNo      | long    | 是    | 页码(默认是第一页)              |
| pageSize    | long    | 是    | 每页显示的记录数(默认 15)         |
| totalRecord | long    | 是    | 查询条件下的总计录数              |
| totalPage   | long    | 是    | 查询条件下的分页                |
| results     | list    | 是    | 请求返回的结果集合               |
| params      | map     | 是    | 查询条件                    |
| success     | boolean | 是    | 请求是否成功 true-成功 false-失败 |

- result里面的响应字段

| 字段名称        | 类型      | 是否必须 | 字段描述                    |
| :---------- | :------ | :--- | :---------------------- |
| id      | long    | 是    | 职位自增id           |
| companyInfosId    | long    | 是    | 关联的公司id        |
| companyName | string    | 是    | 公司名称              |
| positionNo   | long    | 是    | 职位编号                |
| positionName     | string    | 是    | 职位名称               |
| postionStatus      | int     | 是    | 职位状态()                    |
| remark      | string     | 是    | 备注                  |
| serverCreateDate     | date | 是    | 创建时间 |
| publishTime     | date | 是    | 发布时间|

### 示例代码
```json
    //http://localhost:8080/ntq/ntqUser/queryCompanyPositionInfoVoListByCondition.action
	{
  "pageNo": 1,
  "pageSize": 15,
  "totalRecord": 2,
  "totalPage": 1,
  "results": [
    {
      "id": 1,
      "companyInfosId": 1,
      "companyName": "新的测试",
      "positionNo": 20170411000001,
      "positionName": "高级开发",
      "postionStatus": 1,
      "serverCreateDate": 1491894272290,
      "remark": null,
      "publishTime": null
    },
    {
      "id": 3,
      "companyInfosId": 1,
      "companyName": "新的测试",
      "positionNo": 20170411000002,
      "positionName": "高级开发",
      "postionStatus": 1,
      "serverCreateDate": 1491918721618,
      "remark": null,
      "publishTime": null
    }
  ],
  "params": {
    "positionName": "高级开发",
    "postionStatus": 1
  },
  "success": true
}
 
```