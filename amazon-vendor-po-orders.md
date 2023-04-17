- 功能介绍：获取亚马逊PO单列表
- 测试地址：http://dev.equicap.com/api/amazon-vendor-po-orders
- 线上地址：http://api.equicap.com/api/amazon-vendor-po-orders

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
| order_sn | string | 否 | 1TNTW3RS | 订单编号  | 
| status | int | 否 | 10 | 订单状态，10：新建；20：已确认；30：已关闭 | 

- 返回示例：
正确返回示例

````       
{
    "code": 200,
    "msg": "success",
    "data": {
        "page": 1,
        "pages": 10,
        "list": [
            {
                "id": 1,
                "order_sn": "1I9OVOZF", //订单编号
                "vendor_code": "LG13U",  //Vendor code
                "status": 20,  //订单状态
                "order_date": "2022-09-27T05:27:48Z",  //订单时间
                "ship_window_start": "2022-11-25T10:00:00Z",  //发货开始日期
                "ship_window_end": "2022-11-29T10:00:00Z", //发货截止日期
                "payment": 7200, //总金额(单位分)
                "payment_method": "Invoice", //付款方式
                "ship_to_location": "TEB6", //运送地点
                "create_time": "2023-03-15 14:38:13",
                "items": [ //订单明细
                    {
                        "id": 1,
                        "order_id": 1,
                        "product_id": 1,
                        "requested_quantity": 1, //请求数量
                        "accepted_quantity": 1, //接收数量
                        "received_quantity": 1, //已收货数量
                        "outstanding_quantity": 0,//未完成数量
                        "unit_of_measure": "Eaches",//计量单位
                        "unit_size": "1", //每个单位数量
                        "cost_price": 7200, //单位成本(单位分)
                        "vendor_sku": "CTOZGC1RBVDN", //Vendor sku
                        "merchant_suggested_asin": "B09R1HB6FH", //Asin
                        "model_number": "",
                        "item_name": ""
                    },
                    {
                        "id": 2,
                        "order_id": 1,
                        "product_id": 2,
                        "requested_quantity": 0,
                        "accepted_quantity": 1,
                        "received_quantity": 1,
                        "outstanding_quantity": 0,
                        "unit_of_measure": "Eaches",
                        "unit_size": "1",
                        "cost_price": 6750,
                        "vendor_sku": "CTOZGC2BEVDN",
                        "merchant_suggested_asin": "B096S2ZTNG",
                        "model_number": "",
                        "item_name": ""
                    }
                ]
            },
            {
                "id": 2,
                "order_sn": "1TNTW3RS",
                "vendor_code": "LG13U",
                "status": 30,
                "order_date": "2023-03-13T06:16:44Z",
                "ship_window_start": "2023-04-24T07:00:00Z",
                "ship_window_end": "2023-04-27T07:00:00Z",
                "payment": 5500,
                "payment_method": "Invoice",
                "ship_to_location": "TPA2",
                "create_time": "2023-03-15 14:38:14",
                "items": [
                    {
                        "id": 3,
                        "order_id": 2,
                        "product_id": 3,
                        "requested_quantity": 1,
                        "accepted_quantity": 0,
                        "received_quantity": 0,
                        "outstanding_quantity": 0,
                        "unit_of_measure": "Eaches",
                        "unit_size": "1",
                        "cost_price": 5500,
                        "vendor_sku": "CTODSC3GRPO",
                        "merchant_suggested_asin": "B09TB4W64Y",
                        "model_number": "",
                        "item_name": ""
                    }
                ]
            }
        ]
    }
}

````



