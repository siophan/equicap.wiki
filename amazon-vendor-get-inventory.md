- 功能介绍：获取亚马逊产品库存
- 测试地址：http://dev.equicap.com/api/amazon-vendor-get-inventory
- 线上地址：http://api.equicap.com/api/amazon-vendor-get-inventory

- 请求方式：POST
- 请求参数：

Header
| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| token | string | 是 | - | access token  | 

Body

| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| page | int | 否 | 1 | 页数，默认1  | 
| limit | int | 否 | 10 | 每页显示数量，默认10  |  
| vendor_sku | string | 否 | FMHZ63044 | vendor sku  | 
| warehouse_code | string | 否 | EHVN | 仓库编码 | 

- 返回示例：
正确返回示例

````       
{
    "code": 200,
    "msg": "success",
    "data": {
        "page": 1,
        "pages": 1,
        "list": [
            {
                "vendor_sku": "FMHZ63044", //Vendor SKU
                "vendor_code": "6B168", //Vendor Code
                "warehouse_name": "ANB_NJ_US\nEHVD", //仓库名称
                "warehouse_code": "EHVN",//仓库编码
                "available_quantity": 10,//可用数量
                "freeze_quantity": 0,//冻结数量
                "reserve_quantity": 0,//预留数量
                "unavailable_quantity": 5 //不可用数量
            }
        ]
    }
}

````



