Welcome to the Interview wiki!

探探面试：
1. android绘制框架 
2. Event事件机制
*     dispatchOnTouchEvent onInterupetOnTouchEvent onTouchEvent  
*     onClick 在onTouch之后，if（onTouch return true ） onClick 就不执行了
*     view 默认消费掉onTouchEvent。clickable 有区别 button true textView false。
*     设置了setOnTouchListener-> onTouch ->return true;-> onTouchEvent 不会被调用。

3. A activity 里面start B activity，A B各自的生命周期调用顺序，activity启动模式 
4. 动画基础，动画的种类，基于某种轨迹（比如抛物线）的动画怎么实现  
5. Handler机制
6. RxJava相关知识
   消息的分法者Observable  ，消息的消费者Subscriber
   分发者会 分发消息给每个消费者的next ，并最终以onError和onComplete结束
   让代码，思路 更清晰简洁，异步处理


7. 常用的网络框架，图片框架，懂原理，看过源码更佳，设计一个ImageLoader，怎么设计二面主要面项目里面的技术点，需要过一下自己的项目，保证
  每个技术点都熟悉
 ImageLoader：
 1.DisPlay层
 2.RequestQueue
 3.RequestDispath(本地地址，还是服务器地址)
 4.Loader层（LocalLoader ，UrlLoader）
 5.Cache层 ：BitmapCache 接口 DiskCache（DiskLruCache） ，MemoryCache（LruCache 内存缓存我们的策略是使用LRU算法），
  DoubleCache（），MyCache实现 BitmapCache接口 get add remove 方法
8.BitmapDecoder 图片工具类 进行图片压缩
9.Retrofit okHttp volley 
  Retrofit 注重于接口封装 主要封装okHttp
  okHttp  网络请求的高效 HttpUrlConnect  支持http 和https 请求 请求数据量大 文件的下载
  Volley. HttpUrlConnect 和httpClient 只支持http 请求 请求数据量小  

10.网络常见状态码
* 200 请求成功
* 400, Bad Request, 语法错误，服务器无法理解，页面域名不存在或者请求错误
* 404 not found  用户输入的链接 无效
* 500, Internal Server Error 服务器内部错误
