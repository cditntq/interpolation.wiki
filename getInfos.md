# 获取信息  
## 接口描述  
此接口用于获取职位信息   


## 接口地址
    HTTP请求方式: GET
    HTTP请求头类型: Content-Type=application/json
    URI: get/position/getinfos
    返回数据格式: JSON
___

## 接口参数说明
### 请求参数  
| 字段名称     | 类型           | 是否必须  | 字段描述               |
| :---------- | :------------  | :------- | :--------------------- |
| id | String        | 是       | 主键Id     |
| phone  | String           | 否       | 电话号码 |


### 示例代码
```json
	http://localhost:8080/get/position/getinfos?id=247900001
```
___
### 响应参数
| 字段名称      | 类型           | 是否必须  | 字段描述               |
| :----------  | :------------  | :------- | :--------------------- |
| success      | boolean        | 是       | 请求是否成功 true-成功 false-失败   |
| message      | String         | 是       | 响应中文信息            |
| messageParams| Object[]       | 是       | 国际化参数（暂无）       |
| data         | Map            | 是       | 返回响应数据 注：status 1-开通 2-未开通 |

### 示例代码
```json
    // 当请求参数无source
    // 例如： http://dev.erp.shishike.com/api/mind/qryThirdPermission?commercialId=247900001&type=1
	{
	   "success": true,
	   "message": "第三方配置信息查询成功",
	   "messageParams": [],
	   "data": {"list": [   {
              "source_name": "美团外卖",
              "sort_code": 5
           }]
        }
	}


    // 当请求参数有source
    // 例如： http://dev.erp.shishike.com/api/mind/qryThirdPermission?commercialId=247900001&source=18
	{
	   "success": true,
	   "message": "第三方配置信息查询成功",
	   "messageParams": [],
	   "data": {
			"status": 1
		} 
	}
```
