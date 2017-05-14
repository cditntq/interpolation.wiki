# 获取信息  
## 接口描述

## 此接口为求职者根据公司编号查询公司信息

    HTTP请求方式: post
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: /jobSeekerInfo/addJobSeekerResume.action
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称          | 类型   | 是否必须 | 字段描述 |
| :------------ | :--- | :--- | :--- |
|file        |MultipartFile    | 是| 上传的简历 |
| positionNo| Long | 是    | 职位编号 |


### 示例代码
```json
	http://localhost:8080/ntq/jobSeekerInfo/addJobSeekerResume.action
```
___
### 响应参数
| 字段名称    | 类型      | 是否必须 | 字段描述                                  |
| :------ | :------ | :--- | :------------------------------------ |
| success | boolean | 是    | 是否发送成功 true-成功 false-失败 |
| message | String  | 是    | 响应中文信息                                |
| code    | int     | 是    | 响应码                                   |
| data    | List    | 否    | 响应的返回数据                               |
- data的返回值


### 示例代码
