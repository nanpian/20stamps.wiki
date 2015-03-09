用的是这个library,因为instagram本身只有restful的API,没有java的.
https://github.com/sachin-handiekar/jInstagram

具体流程:
用pic2press里面的code举例子, 这个code老了一点,可能和最新的jInstagram有点不一样. 如果懒得改,可以直接用Pic2Press里面的那套jInstagram 的code,而不用最新版

1. 获得token
InstagramAuthView.java
主要就是redirect用户到一个网页登陆,然后获取一个token,这个token要存到用户ParseUser里,以后不用再问了.

2. 用jInstagram 读取图片
InstagramPhotosView.java
主要是用 jinstagram 输入token,然后读取用户照片流.

这里包括
TokenValidationTask - 测试token是否可用

LoadRecentMediaTask - 后台下载数据流

InstagramImageGridAdapter - 展示图片
