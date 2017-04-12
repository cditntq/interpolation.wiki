# 获取信息  
## 接口描述  
此接口用于求职者第一次发送简历等相关信息

## 接口地址
    HTTP请求方式: POST
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: jobSeekerInfo/addJobSeekerInfoAndResume.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  

| 字段名称                    | 类型      | 是否必须 | 字段描述       |
| :---------------------- | :------ | :--- | :--------- |
| id                      | long    | 否    | 求职者id      |
| jobSeekerName           | String  | 是    | 求职者姓名      |
| jobSeekerSex            | long    | 是    | 求职者性别      |
| jobSeekerPhone          | Long    | 是    | 求职者联系电话    |
| jobSeekerEmail          | String  | 是    | 求职者联系邮箱    |
| jobSeekerWeixin         | String  | 是    | 求职者微信      |
| graduateSchool          | String  | 是    | 毕业院校       |
| majorSubjects           | String  | 是    | 专业         |
| graduateDate            | Date    | 是    | 毕业时间       |
| recordOfFormalSchooling | Integer | 是    | 学历         |
| isAddNtqweixin          | Integer | 是    | 是否已添加内推圈微信 |
| jobCode                 | String  | 是    | 职位编码       |
| fileName                | file    | 是    | 简历附件       |

### 示例代码

```json
//localhost:8080/ntq/jobSeekerInfo/addJobSeekerInfoAndResume.action
//此处是表单的请求，不知道前端如何处理 就不提供相应的请求数据。到时候交流对接

```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                              |
| :------ | :------ | :--- | :-------------------------------- |
| success | boolean | 是    | 请求是否成功 true-成功(允许刷新list) false-失败 |
| message | String  | 是    | 响应中文信息                            |
| code    | int     | 是    | 响应码                               |
| data    | List    | 否    | 响应的值:该处为null                      |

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