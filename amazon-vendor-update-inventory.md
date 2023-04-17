- 功能介绍：更新亚马逊产品库存
- 测试地址：http://dev.equicap.com/api/amazon-vendor-update-inventory
- 线上地址：http://api.equicap.com/api/amazon-vendor-update-inventory

- 请求方式：POST
- 请求参数：

Header
| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| token | string | 是 | - | access token  | 

Body

| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| vendor_sku | string | 是 | FMHZ63044 | vendor sku |  
| warehouse_code | string | 是 | EHVN | 仓库编号  | 
| available_quantity | int | 是 | 10 | 可用数量  |  
| unavailable_quantity | int | 否 | 10 | 不可用数量  |  


- 返回示例：
正确返回示例

````       
{
    "code": 200,
    "msg": "success",
    "data": []
}

````



