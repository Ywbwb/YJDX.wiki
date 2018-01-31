Welcome to the YJDX wiki!
# @import vs #import
   
#import相较于#include，避免了重复导入的问题，@import出现在iOS7后，相较于#import，#import执行的只是复制粘贴操作，把整个头文件复制粘贴到当前文件，@import优化了此点，现在的代码内的#import会被默认为@import，不需要做更改
# 17.11.10
## 图片自适应宽高
后台没有传递宽高的数据，只能前端获取到图片后计算。cell内部加载完图片后，根据缓存是否存在，来决定是否刷新tableview。同时根据缓存计算高度。
# 17.11.23 
## find . -name "*.m" -or -name "*.h" -or -name "*.xib" -or -name "*.c" |xargs wc -l  
可查看代码总行数
## static inline内联函数
在c中用来替代表达式形式的宏定义，预编译器实现，没有参数压栈，提高了效率
## static
1. 对于全局变量，防止其他文件中使用extern引用
2. 对于局部变量，局部变量存在栈区，方法执行完毕就会被释放，使用static修饰，会保存至程序结束才会被释放

# 17.11.29
## 语言本地化
新建string file文件，在右侧文件检查器中，点击Localized选择语言。然后会自动生成各语言类别文件，在相应的文件中编写本地化语言。在需要使用的地方用NSLocalizedString(key,coom)调用,当不存在此key对应的value时，会返回key的值。多人开发时候，使用`NSLocalizedStringFromTable(key, tbl, comment)`调用个性化名称的string文件。
还可以直接在代码内通过`[NSUserDefaults standardUserDefaults] valueForKey:@"AppleLanguages"`数组设置本地语言，
## 图片本地化
同语言本地化。在各语言类别文件中替换掉相应的图片就好。

# 17.12.6
## wkwebview的cookie读取问题
8.0中出现的wkwebview，欠缺对于cookie的处理。
1. 以往在uiwebview中通过`[NSHTTPCookieStorage sharedHTTPCookieStorage]`处理cookie在wk中无效，wkwebview并没有用到CookieStorage对cookie进行读取;
2. 以往的通过设置NsmutableUrlRequest的httpField设置cookie，对于wkwebview同样无效，wkwebview会忽略任何的默认网络存储器(NSURLCache, NSHTTPCookieStorage, NSCredentialStorage) 和一些标准的自定义网络请求类(NSURLProtocol等等);
3. 之前的代码在创建wkwbview时，使它们共用一个ProccessPoll，所以它们的的cookie能够共享，但是在使用第三方支付的时候，支付成功回调，跳转支付成功页面，新页面并不能取到之前保存的cookie；而使用本身余额支付（不用跳转第三方），第一次能取到cookie，但是刷新后cookie消失；


总结：1.只能用在iOS11.0中出现的WKHTTPCookieStore对cookie进行管理。
     2.尝试使用jS注入的方式，在每次请求页面的时候设置cookie。

# 17.12.8
1. 代码证明使用js注入cookie的方式,第一次请求往往cookie注入会慢半拍，导致第一次请求失败，在decidePolicyForNavigationResponse中尝试读取response中的headerField的cookie，如果cookie存在则说明注入成功，不存在说明注册失败，则重新加载。（在这个方法内重新加载的好处：请求成功并且收到返回信息，决定是否跳转，这个时候一般可以认为cookie操作已经完成，界面并没有渲染出来，还是加载界面中，做刷新操作不会被用户察觉）
2. 测试发现在这个方法内做重复刷新，也并不能保证cookie写入成功。但是每次在界面完全加载出来手动刷新，下一次加载cookie都会设置成功，猜测在decidePolicyForNavigationResponse之后系统还对cookie做了操作，所以代码改为在didFinishNavigation方法中进行刷新操作，目前为止没有发现异常，在第二次加载时候cookie都已经设置成功

# 17.12.18
![core animation](http://cc.cocimg.com/api/uploads/20160711/1468230232970410.jpg)

# 17.12.19
WKWebView在iOS11前，如果设置了它的scrollView.delegate，在dealloc方法里就要把它置为nil，不然会发生EXC_BAD_ACCESS崩溃。
在iOS11中不会崩溃。[stackoverflow](https://stackoverflow.com/questions/34213352/wkwebview-scrollview-delegate)
这是因为self已经被释放，而指向self的delegate指针没有释放，成为野指针，调用就会崩溃，在iOS11中已经修复