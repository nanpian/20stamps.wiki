- 选照片: 
就是从一堆缩略图中选定了一张照片, 然后把这个照片的清晰图download出来, 把这个清晰图的reference传到下一个屏幕

-个性化:   
用户可以调节图片相对位置,大小, 和添加滤镜. 确定的时候生成两个图. 1是邮票中间被显示出来的那部分, 从滤镜过的清晰图中把这个部分抠出来, 然后缩放到450x360像素(jpg). 2是一个整体的预览图,就和用户在屏幕上一模一样, 背景是透明的,中间是一个邮票预览(png).
此时创建一个Design Object, 加入下列信息, 这个Design就一直传递到之后的所有屏幕
- designLocalId (random)
- deviceId
- Options (对于邮票来说就是H横或者V竖)
-thumb1Local (预览图png)
-thumb2Local  (预览图png)
- sourceLocal (用户图抠出来的那个部分)

-选邮资
显示上一步中已经产生的预览图, 然后让用户选择不同的邮资, 更新屏幕上显示出来的预览上面的邮资数字. 用户确定的时候, 生成一个新的预览图,和原来预览图唯一的不同就是邮资的数字. 再生成一个用来分享的图, 看着是信封+邮票
更新Desing
- deviceName
- price
- thumb1Local  (改过邮资的预览图)
- thumb2Local  (带信封的分享图, jpg)

- 预览页面
展示一下预览图, 如果用户add to cart 就进入cart, 如果用户点击share,就分享thumb2Local 那个图.

进入这个页面后,就存储Design到本地数据库,并且开始上传到后台(另一个Servie里面). Design里面包含了3个ParseFile.  因为用户可能在Design上传后后退到邮资页面重新选择, 所以每次进到这个页面都要清空server相关信息(就是SourceServer, SourceServerUrl这些在上床成功后才出现的东西), 重新上传Desing.
上传的过程和Parse文档里有些不同. 先把3个parse file 单独上传, 都成功后把parse file复制到SourceServer, parse file对应的url复制到SourceServerUrl, (同样对待Thumb1和Thumb2). 再上传Design这个Object.  这样的目的就是把url独立出来.

add to cart的过程就是用现在的Design生成一个OrderItem. 把这个OrderItem存到本地数据库. 

- 互推页面
使用用户清晰图,简单生成一个cards的预览图, 推荐用户把卡片也add to cart,如果用户点击了,生成一个卡片的Design,再生成一个OrderItem,然后加到cart里面. (这个挺费劲的,因为本质上是把之前分成好几部让用户做的事情,现在系统自己全部自己做了, 可以先忽略这个屏幕)

- cart 购物车
主要是个table view 显示本地存储的所有OrderItem. 用户可以改变数量(Count)已经删除OrderItem. 

小结: 到这里,本地数据库里应该有一个Design(很可能已经上传成功了,如果没有,反复尝试上传,凡是成功的就把UploadStatus改成100). 本地数据库里也有一个OrderItem.

- 付款
付款环节其实可以重复使用pic2press里的code. 简单说就是下面几步
- 从cart里所有的Order Item, 生成一个 Order Object
- 把Order Object传到后台,同时检查,所有包含的Design都已经上传成功了(UploadStatus==100)
- 指导用户付款(paypal或者信用卡api)
-付款成功后更新Order Object中Paid到true


关于本地数据库
 我做的时候是真的把所有object都转成json,然后存到本地的file里面. 但是现在parse自己提供了一个Local Database的功能,所以其实可以用这个,不需要自己转json了.

关于后台上传这些
我用Parse习惯了,他和一般的API借口还不大一样, 如果你觉得不好理解,就留着这部分别做. 只要所有需要的信息在本地都有了,我来做和后台的借口也行. 

Design里面图到底什么样子,这是个例子






Design最终上传之后是这样的 Parse所有的东西其实都存Json

	{
        "ACL": {
            "tSM5QPe32N": {
                "read": true,
                "write": true
            }
        },
        "DesignIdLocal": "DI149of5yelm",
        "DeviceId": "Custom Stamp",
        "DeviceName": "1st Class Letter 1oz",
        "Options": [
            "H"
        ],
        "Orientation": "H",
        "Price": 2295,
        "Source2Local": "",
        "SourceLocal": "/var/mobile/Containers/Data/Application/E08A7D66-7402-49AD-A3DA-94E2CD83D0E4/Documents/designsource_DI149of5yelm.jpg",
        "SourceServer": {
            "__type": "File",
            "name": "tfss-dc99458e-4793-4eff-bc7b-24ef8483f057-designsource_DI149of5yelm.jpg",
            "url": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-dc99458e-4793-4eff-bc7b-24ef8483f057-designsource_DI149of5yelm.jpg"
        },
        "SourceServerUrl": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-dc99458e-4793-4eff-bc7b-24ef8483f057-designsource_DI149of5yelm.jpg",
        "TaxableAmount": 1315,
        "Thumb1Local": "/var/mobile/Containers/Data/Application/E08A7D66-7402-49AD-A3DA-94E2CD83D0E4/Documents/designpreviewtwo_DI149of5yelm.png",
        "Thumb1Server": {
            "__type": "File",
            "name": "tfss-73c74d20-8213-47f8-89e5-0733341e9a0b-designpreviewtwo_DI149of5yelm.png",
            "url": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-73c74d20-8213-47f8-89e5-0733341e9a0b-designpreviewtwo_DI149of5yelm.png"
        },
        "Thumb1ServerUrl": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-73c74d20-8213-47f8-89e5-0733341e9a0b-designpreviewtwo_DI149of5yelm.png",
        "Thumb2Local": "/var/mobile/Containers/Data/Application/E08A7D66-7402-49AD-A3DA-94E2CD83D0E4/Documents/designpreviewtwo_DI149of5yelm.jpg",
        "Thumb2Server": {
            "__type": "File",
            "name": "tfss-501e671a-513f-4fd0-b370-ac884e963450-designpreviewtwo_DI149of5yelm.jpg",
            "url": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-501e671a-513f-4fd0-b370-ac884e963450-designpreviewtwo_DI149of5yelm.jpg"
        },
        "Thumb2ServerUrl": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-501e671a-513f-4fd0-b370-ac884e963450-designpreviewtwo_DI149of5yelm.jpg",
        "UploadStatus": 0,
        "User": {
            "__type": "Pointer",
            "className": "_User",
            "objectId": "tSM5QPe32N"
        },
        "createdAt": "2014-12-27T17:39:28.754Z",
        "objectId": "nZX1JqNXtQ",
        "updatedAt": "2014-12-27T17:39:28.754Z"
    }


每一个Order Item是这样的 (里面ship相关的东西都可以忽略)

	{
        "ACL": {
            "mgf1PFhbzb": {
                "read": true,
                "write": true
            }
        },
        "Count": 1,
        "Customized": true,
        "DesignIdLocal": "DIdcir3oz9q8",
        "DesignIdParse": "vm9uzUr3TZ",
        "DeviceId": "Custom Stamp",
        "DeviceName": "1st Class Letter 1oz",
        "ExpressShipPrice": 650,
        "InCart": true,
        "Option": "H",
        "OrderIdParse": "",
        "Price": 2295,
        "ProductionState": "",
        "ShipTrackNumber": "",
        "Shipping": "Standard Shipping",
        "StandardShipPrice": 300,
        "TaxableAmount": 1315,
        "Thumb1Local": "/Users/anli/Library/Developer/CoreSimulator/Devices/2EB905F1-D280-490D-AFCB-CDA77BE437A7/data/Containers/Data/Application/9FDAD873-0AFE-4265-AD94-DF4BE7642663/Documents/designpreviewtwo_DIdcir3oz9q8.png",
        "Thumb1Server": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-f0dfae50-da3a-4b88-acb6-2dfa04109869-designpreviewtwo_DIdcir3oz9q8.png",
        "User": {
            "__type": "Pointer",
            "className": "_User",
            "objectId": "mgf1PFhbzb"
        },
        "createdAt": "2014-12-19T00:21:07.394Z",
        "objectId": "qtuLoR4T8j",
        "updatedAt": "2014-12-19T00:21:07.394Z"
    }


一个Order是这样的(这个Order里面只有一个OrderItem, 可以有好几个的,就是那些array和list会包含多个元素而已)

	{
        "ACL": {
            "mgf1PFhbzb": {
                "read": true,
                "write": true
            }
        },
        "BillingAddress": {
            "City": "Santa Clara",
            "Country": "US",
            "Email": "will@mojave.net",
            "FirstName": "An",
            "LastName": "LI",
            "NickName": "",
            "Phone": "",
            "State": "California",
            "Street1": "2282 Creek Bed Ct",
            "Street2": "",
            "Zip": "95054"
        },
        "CouponCode": "",
        "CouponSave": 0,
        "ExpressShippingFee": 700,
        "OrderEmailSent": true,
        "OrderItemListJSONArray": [
            {
                "Count": 1,
                "Customized": true,
                "DesignIdLocal": "DIdcir3oz9q8",
                "DesignIdParse": "vm9uzUr3TZ",
                "DeviceId": "Custom Stamp",
                "DeviceName": "1st Class Letter 1oz",
                "ExpressShipPrice": 650,
                "Option": "H",
                "Price": 2295,
                "ProductionState": "",
                "ShipTrackNumber": "",
                "Shipping": "Standard Shipping",
                "StandardShipPrice": 300,
                "TaxableAmount": 1315,
                "Thumb1Local": "/Users/anli/Library/Developer/CoreSimulator/Devices/2EB905F1-D280-490D-AFCB-CDA77BE437A7/data/Containers/Data/Application/9FDAD873-0AFE-4265-AD94-DF4BE7642663/Documents/designpreviewtwo_DIdcir3oz9q8.png",
                "Thumb1Server": "http://files.parsetfss.com/c0544394-c638-47be-9054-cd6569871fa3/tfss-f0dfae50-da3a-4b88-acb6-2dfa04109869-designpreviewtwo_DIdcir3oz9q8.png"
            }
        ],
        "OrderItemListParseObject": [
            {
                "__type": "Pointer",
                "className": "OrderItem",
                "objectId": "qtuLoR4T8j"
            }
        ],
        "OrderNumber": 1001149,
        "PaymentPaid": true,
        "PaymentSource": "Visa7652",
        "PaymentTransactionId": "ch_5LwOfEo5fRULWx",
        "ProductCharge": 2295,
        "ProductionState": "Pending",
        "ShipDate": "",
        "ShipStatus": "Not Shipped",
        "ShippingAddress": {
            "City": "Santa Clara",
            "Country": "US",
            "Email": "will@mojave.net",
            "FirstName": "An",
            "LastName": "LI",
            "NickName": "",
            "Phone": "",
            "State": "California",
            "Street1": "2282 Creek Bed Ct",
            "Street2": "",
            "Zip": "95054"
        },
        "ShippingCharge": 700,
        "StandardShippingFee": 350,
        "Tax": 115,
        "TaxableProductCharge": 1315,
        "ThirdShippingFee": 1861,
        "TotalCharge": 3110,
        "TrackingNumberArray": [
            "12345"
        ],
        "User": {
            "__type": "Pointer",
            "className": "_User",
            "objectId": "mgf1PFhbzb"
        },
        "UserEmail": "will@mojave.net",
        "createdAt": "2014-12-19T00:21:07.580Z",
        "objectId": "4ocUKFq9I1",
        "updatedAt": "2014-12-19T00:22:54.635Z"
    }


