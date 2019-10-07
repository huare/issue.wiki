【2019-10-7】

# 日报 Issue Day 
## Android阅后即焚

#### 思路：

​	1，分析阅后即焚的需求应用场景（开启阅后即焚，从聊天对话页面退出后再次打开的已读消息全部焚毁）

​	2，找到焚消息事件的触发数据属性（消息已读，消息是否属于焚毁类消息）

​	3，找出最核心的（聊天页面新收到的焚消息与历史已焚消息的）业务切分点

​	4，开启与关闭焚功能的双方状态同步

​	5，接收到同步状态，通知UI注册过焚状态监听的事件进行焚状态的对应UI更新（会话列表状态显示，发送消息当前的焚状态，更多设置开关状态）



#### 实现步骤：

##### 1，设置阅后即焚开关

```
//UserSetActivity

//切换UI按钮状态
private void changeFireSwitch() {
        if (switch_fire.isSwitchOpen())  {
            switch_fire.closeSwitch();
        } else {
            switch_fire.openSwitch();;
        }
    }
    
    //请求服务设置fire状态
    private void asyncSetFire(int fire) {
    
    	//request post set fire status
    	
    }
    
    //请求服务成功
    void onAsyncFireStatus(String result) {
      //本地更新缓存fire状态
    	updateFireStatus（fire）；
    	//透传通知好友更新fire状态
    	cmdFireToFriend（fire）；
    	
    	//如果设置失败，还原会按钮状态
    	changeFireSwitch（）； 
    }

    private void updateFireStatus(int fire) {
        FriendsCacheInfo friend = FriendsCacheManager.getFromCache(dataBean.getUser_id());
        if (friend == null) return;
        friend.setIs_yhjf(fire);
        FriendsCacheManager.saveSingle(friend);
    }

    private void cmdFireToFriend(int fire) {
        try {
            EMMessage cmdMsg = EMMessage.createSendMessage(EMMessage.Type.CMD);
            EMCmdMessageBody cmdBody = new EMCmdMessageBody("");
            cmdMsg.setAttribute("cmdFireStatus", fire);
            cmdMsg.setAttribute("type", "fire");
            cmdMsg.setTo(dataBean.getUser_id());
            cmdMsg.addBody(cmdBody);
            EMClient.getInstance().chatManager().sendMessage(cmdMsg);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

```



##### 2，拉取好友列表及接收透传状态

```
//BaseContactListFragment
//好友列表缓存本地
void asyncFriends();

void onSuccess(String result) {
	//本地缓存firends
}


//MainXActivity 统一接受cmd透传
public void onCmdMessageReceived(List<EMMessage> messages) {

	//阅后即焚cmd
	if ("fire".equals(message.getStringAttribute("type", ""))) {
        int fire = message.getIntAttribute("cmdFireStatus", 0);
        //更新本地缓存fire状态
        FriendsCacheInfo friend = FriendsCacheManager.getFromCache(message.getFrom());
        if (friend == null) return;
        friend.setIs_yhjf(fire);
        FriendsCacheManager.saveSingle(friend);


				//通知UI注册接收fire状态
        JSONObject params = new JSONObject();
        params.put("fire", fire);
        params.put("userId", message.getFrom());
        EventBus.getDefault().post(params);
    }
}

```



##### 3，所有注册fire状态的UI

```
//ChatListFragment 会话列表
/**
 * 在更多设置页面接收到fire的透传消息
 * @param params
 */
@Subscribe(threadMode = ThreadMode.MAIN)
public void onMessageEvent(JSONObject params) {
		//刷新会话列表的fire状态
    if (chatXAdapter != null) chatXAdapter.notifyDataSetChanged();
}

//adapter更新fire
FriendsCacheInfo friend = FriendsCacheManager.getFromCache(username);
myholder.iv_fire.setVisibility(friend != null && friend.getIs_yhjf() == 1 ? View.VISIBLE : View.GONE);


//UserSetActivity 设置fire开关页面，同步开关状态

/**
 * 在更多设置页面接收到fire的透传消息
 * @param params
 */
@Subscribe(threadMode = ThreadMode.MAIN)
public void onMessageEvent(JSONObject params) {
    try {
        if (params.has("fire") && params.has("userId")) {
            //如何当前userId与透传的user是同一个人，直接更新开关状态
            if (dataBean.getUser_id().equals(params.getString("userId"))) {
                changeFireSwitch();
            }
        }
    } catch (JSONException e) {
        e.printStackTrace();
    }
}
```



##### 4，聊天对话展示焚消息（最后一条焚消息之前的消息根据消息已读和焚状态进行焚状态展示）

```
//BaseXChatMessageAdapter控制焚消息展示：拿到第一次加载数据的最后一条焚消息position

//打开聊天对话页面是否是第一次加载数据
private boolean isFirstLoading = true；	

//获取第一次加载的数据中，最后一天焚消息的position
private int lastFiredPosition = -1；			


private void refreshList() {
   List<EMMessage> var = conversation.getAllMessages();
   int n = 0;
   for (EMMessage emMessage : var) {
     //载入聊天对话，只获取第一次载入数据中最后一条已读并且被焚message的postion
     if (isFirstLoading) {
         if (emMessage.isAcked() && emMessage.getIntAttribute(ATT_FIRE_KEY, 0) == 1) {
             lastFiredPosition = n;
         }
     }
     n++;
   }
   isFirstLoading = false;
}          

```

```
 //列表渲染
 
 //根据position获取该消息是否展示为焚状态消息
 private boolean hasFired(int position, EMMessage message) {
        //小于最后一条已读且已焚的消息，根据状态返回是否要焚
        return position <= lastFiredPosition && message.getBooleanAttribute(ATT_FIRE_KEY, false) && message.isAcked();
 }
 
 
 //对应position渲染的view type
 public int getItemViewType(int position) {
    EMMessage message = getItem(position);
    if (hasFired(position, message)) {
        return message.direct() == EMMessage.Direct.RECEIVE ? MESSAGE_TYPE_RECV_FIRE : MESSAGE_TYPE_SEND_FIRE;
    }
 }
 
 //根据postion渲染对应焚状态的view
 public View getView(final int position, View convertView, ViewGroup parent) {
 	//已焚message，对应FirePresenter
  if (hasFired(position, message)) {
      return new ChatNewFirePresenter();
  }
 }
```



##### 6，功能扩展

​	1，会话列表最后一条消息展示

```
if (lastMessage.isAcked() && lastMessage.getIntAttribute(ATT_FIRE_KEY, 0) == 1) {
    myholder.message.setText("[该消息阅后已焚]");
} else {
    myholder.message.setText(string, TextView.BufferType.SPANNABLE);
}
```




【2019-9-24】

# 日报 Issue Day 2 

## ImageView适配普通图片与GIF思考

## 问题：

1，原生ImageView不能支持GIf动画

2，使用第三方（如：Glide，Pissco等）前提是必须知道该资源是Gif进行asGif配置才可以

3，更真实的应用场景是不知道图片源是否是jpg或者gif



## 思路：

1，用第三方或者自己扩展ImageView的提前都是：拿到图片的类型（jpg，png，gif等）



2，获取类型方式：

```
方法一：通过图片后缀名获得图片格式
```

大多数方法都是通过获取图片的后缀名来辨别图片的类型，其实这样并不能正确的获取到图片的格式，图片的后缀名并不能说明这个图片的真正格式是什么。

```
方法二：通过图片头部标识
```

这是一种比较靠谱的方法，通过文件的头部标识来获取图片的格式，这个方法虽然靠谱，但比较麻烦。（如果是bitmap读取头标识，需要把bitmap读成byteBuffer无形开辟一倍的图片内存空间，如果是从File读取前几个字节，那已经有了文件岂不是用Options更方便

```
方法三：通过BitmapFactory.Options获取
```

Android自带的BitmapFactory.Options正确的获取图片格式

```
综合看来拿到图片格式只能是第三种方法

```



3，再拿到图片宽高（既然用OPtions方式拿图片类型，宽高就顺手拿到了），进行ImageView宽高比换算，让View看起来跟舒服



4，下载图片不可能自己现写框架了，找一个可以实现文件下载的成熟框架，有了文件就可以拿到所需的所有数据



5，有了图片下载，拿到图片相关数据！用成熟的Glide分别进行asGif与asBitmap加载图片就可以了



## 实用：

```
Glide.with(context).downloadOnly().load(imgpath).into(new SimpleTarget<File>() {
                    @Override
                    public void onResourceReady(@NonNull File resource, @Nullable Transition<? super File> transition) {
                    		//下载成功，获取类型和宽高
                        BitmapFactory.Options options = new BitmapFactory.Options();
                        options.inJustDecodeBounds = true;
                        BitmapFactory.decodeFile(resource.getAbsolutePath(), options);
                        setImageViewLayoutParams(imageView, options.outWidth, options.outHeight);

                        String mimeType = options.outMimeType;
                        System.out.println("图片类型1：" + mimeType);

                        //自定义的判断是否为GIF的工具类
//                        boolean isGif = PictureMimeType.isGif(mimeType);

                        Glide.with(context).load(resource).into(imageView);
                    }
                });
```



## 总结：

Glide先用它进行文件下载，下载到文件获取相关属性，再次用Glide把File加载到View上



## 优缺点：

简介有效，稳定很巧妙的解决了ImageView不能Gif的问题。

但是效率低做两次load，把正常一次load拆分成2次（先load到本地，再从本地load到内存）





## 深入思考

1，是否可实现轻量级的GifImageView框架自动支持普通图片和Gif

2，支持自动进行宽高比缩放

3，Bitmap能更简单有效的读出图片头部标识

4，重写所有的set资源方法，识别出gif和普通图片（普通图片走系统正常流程，gif图片用Movie循环播放）

总结：识别头部标识核心解决，便可以封装出非常简洁的自动适配普通图片和Gif的VIew




【2019-9-23】

# 日报 Issue Day1 

## 悬浮框 

解决在线视频缩略成小框，可以任意拖动位置



实现思路：

1，当用户点击最小化按钮的时候，最小化我们的视频通话Activity（这时Activity处于后台状态），

2，移除原先在Activity的视频画布

3，通过service创建开启悬浮框

4，新建一个新的视频画布SurfaceView，将画面动态添加到悬浮框里面去

5，监听悬浮框的触摸事件，让悬浮框可以拖拽移动；监听悬浮框的点击事件，

6，重写FloatView的onTouch事件实现拖到

7，点击悬浮框事件：移除悬浮框里面新建的那个视频画布，然后重新调起我们在后台的视频通话Activity

8，拉起的视频通话界面，恢复视频通话到SurfaceVIew



### 1，Manifest配置

`  <!-- 悬浮窗权限 -->
  <uses-feature android:name="android.permission.SYSTEM_ALERT_WINDOW" />
  <service android:name=".service.FloatVideoWindowService"/>
`



### 2，动态申请权限打开悬浮框

```
public void openMinWindow() {
    if (!FloatVideoWindowService.isStarted) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {//判断系统版本
            if (!Settings.canDrawOverlays(this)) {
                Toast.makeText(this, "当前无权限，请授权", Toast.LENGTH_SHORT);
                startActivityForResult(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:" + getPackageName())), 0);
            } else {
                serviceIntent = new Intent(VideoNewCallHXActivity.this, FloatVideoWindowService.class);
                startService(serviceIntent);
                moveTaskToBack(true);
            }
        } else {
            serviceIntent = new Intent(VideoNewCallHXActivity.this, FloatVideoWindowService.class);
            startService(serviceIntent);
            moveTaskToBack(true);
        }
    }
}

@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == 0) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            if (!Settings.canDrawOverlays(this)) {
                Toast.makeText(this, "授权失败", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(this, "授权成功", Toast.LENGTH_SHORT).show();
                serviceIntent = new Intent(VideoNewCallHXActivity.this, FloatVideoWindowService.class);
                startService(serviceIntent);
                moveTaskToBack(true);
            }
        }
    }
}
```

## 3，FloatView创建

```
private void initWindow() {
    mWindowManager = (WindowManager) getSystemService(Context.WINDOW_SERVICE);
    inflater = LayoutInflater.from(getApplicationContext());
    mFloatingLayout = inflater.inflate(R.layout.layout_window, null);
    oppositeSurface = mFloatingLayout.findViewById(R.id.opposite_surface);
    wmParams = getParams();
    EMClient.getInstance().callManager().setSurfaceView(null, oppositeSurface);
}

private WindowManager.LayoutParams getParams() {
    wmParams = new WindowManager.LayoutParams();
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        wmParams.type = WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY;
    } else {
        wmParams.type = WindowManager.LayoutParams.TYPE_SYSTEM_ALERT;
    }
    wmParams.format = PixelFormat.RGBA_8888;
    //设置可以显示在状态栏上
    wmParams.flags = WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL | WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE;
    wmParams.width = WindowManager.LayoutParams.WRAP_CONTENT;
    wmParams.height = WindowManager.LayoutParams.WRAP_CONTENT;
    //这是悬浮窗居中位置
    wmParams.gravity = Gravity.LEFT | Gravity.TOP;
    //70、210是我项目中的位置哦
    wmParams.x = ((WindowManager)this.getSystemService(Context.WINDOW_SERVICE)).getDefaultDisplay().getWidth() - ScreenUtils.dip2px(this, 100) - 100;
    wmParams.y = 210;
    return wmParams;
}


  //addView添加进phonewindow
  mWindowManager.addView(mFloatingLayout, wmParams);
```

## 4，FloatView（悬浮框）拖动及点击

```
private int mTouchStartX, mTouchStartY, mTouchCurrentX, mTouchCurrentY;
private int mStartX, mStartY, mStopX, mStopY;
private boolean isMove;
private class FloatingListener implements View.OnTouchListener {

    @Override
    public boolean onTouch(View v, MotionEvent event) {
        int action = event.getAction();
        switch (action) {
            case MotionEvent.ACTION_DOWN:
                isMove = false;
                mTouchStartX = (int) event.getRawX();
                mTouchStartY = (int) event.getRawY();
                mStartX = (int) event.getX();
                mStartY = (int) event.getY();
                break;
            case MotionEvent.ACTION_MOVE:
                mTouchCurrentX = (int) event.getRawX();
                mTouchCurrentY = (int) event.getRawY();
                wmParams.x += mTouchCurrentX - mTouchStartX;
                wmParams.y += mTouchCurrentY - mTouchStartY;
                mWindowManager.updateViewLayout(mFloatingLayout, wmParams);

                mTouchStartX = mTouchCurrentX;
                mTouchStartY = mTouchCurrentY;
                break;
            case MotionEvent.ACTION_UP:
                mStopX = (int) event.getX();
                mStopY = (int) event.getY();
                if (Math.abs(mStartX - mStopX) >= 1 || Math.abs(mStartY - mStopY) >= 1) {
                    isMove = true;
                }
                break;
        }
        return isMove;
    }
}
```

## 5，FloatView绑定Toutch与click

```
mFloatingLayout.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {

    }
});
mFloatingLayout.setOnTouchListener(new FloatingListener());
```



## 6，VideoActivity后台与前台切换

```
/*************必须要配置启动模式为：singleInstance  *****************/

//通过service打开浮框，将自己切入后台
serviceIntent = new Intent(VideoNewCallHXActivity.this, FloatVideoWindowService.class);
startService(serviceIntent);
moveTaskToBack(true);


//浮框click事件，将视频页拉回前台
mFloatingLayout.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    Intent intent = new Intent(getApplicationContext(), VideoNewCallHXActivity.class);
                    startActivity(intent);
                }
            });
```

