- 功能介绍：获取亚马逊DF单列表
- 测试地址：http://dev.equicap.com/api/amazon-vendor-df-orders
- 线上地址：http://api.equicap.com/api/amazon-vendor-df-orders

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
| status | int | 否 | 10 | 订单状态，10：新建；20：已确认；30：已发货；40：已取消 | 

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
                "order_sn": "Gf2JqDRX2", //订单编号
                "vendor_code": "6B168",  //Vendor code
                "customer_order_sn": "113-7167520-6810656", //客户订单号
                "tenant_id": 1,
                "status": 30, //订单状态
                "ship_method": "UPS_GR_RES", //发货方式
                "required_ship_date": "2023-03-13T21:00:00Z",//要求发货时间
                "promised_delivery_date": "2023-03-18T06:59:59Z",//要求收货时间
                "order_date": "2023-03-12T11:29:33Z",//订单时间
                "received_date": "2023-03-12T11:29:33Z",//收货时间
                "payment": 4300,//支付金额（单位分）
                "recipient": "Irmel",//收件人姓名
                "phone_number": "4073465707",//手机号码
                "address": "  ",//地址
                "city": "LIBERAL",//城市
                "state": "KS",//州
                "country": "US",//国家
                "zip_code": "67901-4710",//邮编
                "create_time": "2023-03-15 14:41:59",
                "warehouse_name": "JTR_CA_US",//仓库名称
                "warehouse_code": "BVAJ",//仓库编号
                "items": [//订单明细
                    {
                        "id": 1,
                        "order_id": 1,
                        "product_id": 140,
                        "quantity": 1,//产品数量
                        "unit_of_measure": "Each",//计量单位
                        "cost_price": 0,//成本价
                        "tracking_number": "", //物流跟踪号
                        "item_name": "Coastrail Outdoor Canopy Folding Camping Chair with Multi-Position Adjustable Sun Shade Lawn Chair, SPF 50+ Sun Protection with Cup Holder & Storage Pockets, Portable Design for Beach, Camping, Patio",
                        "merchant_suggested_asin": "B0BCK26YZF",//Asin
                        "vendor_sku": "CTOCCC1BEINC"//Vendor sku
                    }
                ]
            }
        ]
    }
}

````



