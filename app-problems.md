首页
- 背景图片刚显示的时候会跳一下,像是在自己调节高度

选照片
- 如果手机没有照片,就crash

- 进入一个相册之后,上方的导航条就没有了
- 进入一个相册之后, 缩略图好像长宽比改变了,图像被变形了
- 进入一个相册之后, 缩略图的方向好像是默认的,没有调节(这个bug可能和手机有关, 三星的没事, lg的有这个问题). 在android自己的读取文件控件中, 图片的方向是被调整得和照照片时一样的

- facebook登陆, 貌似我这边facebook没有设置好, 我去查看一下
strings.xml 里改facebook_app_id 为 649964085080007
另外我需要一个你的development key hash 用来给facebook,这样你自己dev test的时候可以连上facebook
on widnows run
keytool -exportcert -alias androiddebugkey -keystore %HOMEPATH%\.android\debug.keystore | openssl sha1 -binary | openssl base64

on mac run
keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore | openssl sha1 -binary | openssl base64
facebook还希望你加这样的一些call进去,我直接截图了




滤镜
-gray和yellow 的可以用,其他的一点就重启Activity,或者是不管用然后点其他滤镜也不起任何作用
