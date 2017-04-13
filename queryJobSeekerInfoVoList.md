# 获取信息  
## 接口描述  
此接口已发布职位的公司查看求职者的简约信息 todo  需要处理工作年限


## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: companyPositionInfo/queryJobSeekerInfoVoList.action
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

| 字段名称         | 类型     | 是否必须 | 字段描述 |
| :----------- | :----- | :--- | :--- |
| positionNo   | int    | 是    | 职位编号 |

### 示例代码

```json
  {
      "pageNo": 1,
      "pageSize": 15,
      "params": {
       "positionNo": "20170411000001"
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

### 示例代码
```json
    //http://localhost:8080/ntq/companyPositionInfo/queryJobSeekerInfoVoList.action
{
  "pageNo": 1,
  "pageSize": 15,
  "totalRecord": 2,
  "totalPage": 1,
  "results": [
    {
      "jobSeekerName": "杨爽",
      "jobSeekerPhone": 15123247202,
      "recordOfFormalSchooling": 3
    },
    {
      "jobSeekerName": "木易爽",
      "jobSeekerPhone": 15123247203,
      "recordOfFormalSchooling": 3
    }
  ],
  "params": {
    "positionNo": "20170411000001"
  },
  "success": true
}
 
```