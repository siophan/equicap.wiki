- 功能介绍：获取仓库列表
- 测试地址：http://dev.equicap.com/api/warehouses
- 线上地址：http://api.equicap.com/api/warehouses

- 请求方式：POST
- 请求参数：
Header

| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| token | string | 是 | - | access token  |  

- 返回示例：
正确返回示例

````       
{
    "code": 200,
    "msg": "success",
    "data": [
        {
            "id": 1,
            "warehouse_code": "EHVN", //编号
            "warehouse_name": "ANB_NJ_US\nEHVD", //名称
            "status": 1, 
            "address_line_1": "1665 Jersey Ave", //地址第一行
            "address_line_2": "", //地址第二行
            "address_line_3": "", //地址第三行
            "city": "North Brunswick", //城市
            "state": "CA", //州
            "country": "US",  //国家
            "zip_code": "08902",  //邮编
            "create_time": "2023-04-10 14:12:37",
            "update_time": "2023-04-10 14:12:40",
            "deleted": 0
        },
        {
            "id": 2,
            "warehouse_code": "BOLL",
            "warehouse_name": "COPE_CA_US",
            "status": 1,
            "address_line_1": "10985 Oleander Ave",
            "address_line_2": "",
            "address_line_3": "",
            "city": "Fontana",
            "state": "CA",
            "country": "US",
            "zip_code": "92337",
            "create_time": "2023-04-10 14:12:40",
            "update_time": "2023-04-10 14:12:43",
            "deleted": 0
        }
    ]
}

````



