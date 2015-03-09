- project需要加上Parse 的lib 和facebook自己的lib


- 读取图片前先要登陆facebook,使用parse自己的code, 例子在这里
https://parse.com/docs/android_guide#fbusers
不知道这个有没有中文版,整体上挺好懂的,他有code sample

pic2pres的登陆code在
DesignChooseImageFragment.java  - doFacebookConnectForFacebookClick()
重点是要求得到Email和Photos权限		ParseFacebookUtils.link(ParseUser.getCurrentUser(),Arrays.asList(Permissions.User.EMAIL,Permissions.User.PHOTOS
				),getActivity(), REQUEST_CODE_SELECT_FACEBOOK_CONNECT, new SaveCallback(){});

这个call之后facebook的token就被自动存储了,我们不需要手动存到任何地方.


-读取图片环节
pic2press里面老code貌似还能用
-com.pic2press.android.app.facebook  这里package里包括了一些data object和一个叫做FbAlbumStore的. 这个FbAlbumStore负责所有的读取照片工作.

具体显示是在
FacebookAlbumView.java  - album列表, 主要是AlbumTask和FbAlbumListAdapter
FaceookPhotoView.java - 一个album里面的照片列表, 主要看FbPhotoTask 和 ImageGridAdapter
FacebookPhotoDetailsView.java  - 显示一张照片,其实就是fbPhoto.getSourceImageUrl()
