app 后台是Parse, 所有的数据都是以Parse Object的形式存在app和后台的. 包括用户账户系统也是Parse User.  他们有个中文文档, 不知道速度如何. 

https://www.parse.com/docs/cn/android_guide

在pic2press android app (下文简称p2p )里面, domain package里都是和数据, parse相关的class. 可以参考. 我简单介绍每个class的用途和内容


Address  Class
不是parse class, 就是代表一个地址信息, 读存的时候是作为 jsonObject的
比如后台看到的是这样的. 
{
  "City": "White Oak",
  "Country": "US",
  "Email": "art.albine@gmail.com",
  "FirstName": "Arthur",
  "LastName": "Albine ",
  "NickName": "",
  "Phone": "",
  "State": "Pennsylvania",
  "Street1": "1407 Clearview Ave",
  "Street2": "",
  "Zip": "15131"
}

Device Class
不是parse class, 是写死在app里面的, p2p里面这个弄得过于复杂了. 代表的是产品种类, 比如邮票是一个device, 卡片是一个device.  之所以叫device是因为最开始的code是写个只做手机壳的软件的. 呵呵   包含以下几个信息.
-deviceId  永不变
-deviceName 给人看
-price 默认价钱 int 美分

Coupon Class
是Parse class, 打折码信息.  用户填写打折码, app问server读取对应的coupon object, 根据coupon object的内容觉得打折价格.
请参看p2p 里面得class code

Design Class
是Parse class, 代表用户对一个产品的一个定制. , 重要的几个是
- DesignIdLocal  随机生成的本地id, 只对应本地
- DesignIdParse 存储到parse之后 ,parse分配的唯一id
- UploadStatus int 100代表图片数据已经完全上传到parse了
- Thumb.... 一堆, 代表生成的用户预览图
- Source... 一堆, 代表用户原始照片图(或者被处理过的原始照片图)
- ... Local  本地图片文件
- ... Server ParseFile object
- ... ServerUrl  ParseFile object存储成功后, 所对应的网址

OrderItem Class
是Parse class, 代表被购买的一个Design. 具体内容参看p2p app code
这个class主要用途是帮助购物车显示信息. 里面包括一个design中最基本的信息, 和其他的东西, 最重要的是Count 代表用户买了几个.

p2p里这个class还有一些shipping方面的东西, 可以忽律, 没有用. shipping 真正是在Order class里处理的. 


Order Class
是Parse class, 代表用户的一个订单. 一个订单里可以有多个产品,每个产品对应一个Order Item. 具体内容参看p2p app code
主要内容有
- billingAddress
- shippingAddres
- couponCode
- 3中不同的shipping方式的价格
- 用户email
- orderItem Json List - 纯文字的, 把所有orderItem弄成一个josn array
- orderItem parse list - 一个array ,里面都是存储好的 parse OrderItem object. 
这里是有点乱和多余, 我忘记了当初为什么要这样子做, 在介绍checkout步骤时 我会详细说这个是怎么弄的.

CardTemplate
是Parse class, 代表我们提供的卡片模板. 这个在p2p app 里没有. 之所以选择做成parse, 是方便我们随时增加模板.
主要内容就是
- templateId  不变的
- sortOrder  int 显示数学,小数排名靠前
- coverImageUrl 样例图片
- sampleImageUrl 样例中的用户图片
- frontTemplateUrl 模板图片(透明的,覆盖在用户图片上)
- backTemplateUrlArray 卡片后面选项(这是一个array,array里面每个元素是dictionary)

Idea
这个没用,暂时可以忽略

FeatureImage
这个是Parse class, 是我们提供的邮票设计图案. 里面就一个内容
-SourceUrl 图片的下载地址.








