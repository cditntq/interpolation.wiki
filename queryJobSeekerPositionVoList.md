# 获取信息  
## 接口描述  
此接口用于求职者查看自己的职位列表list(处理状态没有处理好需要重新设置)


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI:jobSeekerInfo/queryJobSeekerPositionVoList.action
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
| positionNo  | String   | 否    | 职位编号    |

| serverCreateDate   | date   | 否    | 投递时间  |
| positionName  | String | 否    | 职位名称                                     |
| companyName  | String | 否    | 公司名称                                     |




### 示例代码

```json
 {
      "pageNo": 1,
      "pageSize": 15,
      "params": {
       "companyName": "123123"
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
| positionId      | long    | 是    | 职位id           |
| companyInfosId    | long    | 是    | 关联的公司id        |
| companyName | string    | 是    | 公司名称              |
| positionNo   | long    | 是    | 职位编号                |
| positionName     | string    | 是    | 职位名称               |                 |
|dealStatus|string|是|处理状态

### 示例代码
```json
    //http://localhost:8080/ntq/jobSeekerInfo/queryJobSeekerPositionVoList.action
	{
  "pageNo": 1,
  "pageSize": 15,
  "totalRecord": 1,
  "totalPage": 1,
  "results": [
    {
      "positionId": 13,
      "companyInfosId": 15,
      "companyName": "123123",
      "positionNo": 20170510000001,
      "positionName": "aaaaaaaaaa",
      "dealStatus": 1,
      "serverCreateDate": 1494120071000
    }
  ],
  "params": {
    "companyName": "123123"
  },
  "success": true
}
 
```