# 获取信息  
## 接口描述  
此接口用于已发布的企业登录到详情页面的验证  


## 接口地址
    HTTP请求方式: GET
    HTTP请求头类型: Content-Type:application/json;charset=UTF-8
    URI: companyPositionInfo/verifyRedirect.action?phoneNumber=15123247202&&verifyCode=1
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称     | 类型           | 是否必须  | 字段描述               |
| :---------- | :------------  | :------- | :--------------------- |
| phoneNumber | Long        | 是       | 公司电话    |
| verifyCode  | String           | 是      | 验证码 |


### 示例代码
```json
	http://localhost:8080/ntq/companyPositionInfo/verifyRedirect.action?phoneNumber=15123247112&verifyCode=1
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
    // 例如： http://localhost:8080/ntq/companyPositionInfo/verifyRedirect.action?phoneNumber=15123247211&verifyCode=1
	{
        "success": true,
        "code": 1000,
        "message": "操作成功",
        "data": null
       }


 
```
