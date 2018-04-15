###iOS开发
用来记录本仓库的知识点，加上自己的理解。如有错误，欢迎指出。

###  GCD  [Demo文章]
###  NSOperation和NSOperationQueue相关 [NSOperation文章]
###  [Runtime相关](https://www.jianshu.com/p/e40d9ecaa033)
### [pod install 和 pod update](https://www.jianshu.com/p/d92226205557)
### [transform和CATransform3D](https://www.jianshu.com/p/4c6769986b10)
### [约束优先级](https://www.jianshu.com/p/036c467fce4d)
### [Masonry小记](https://www.jianshu.com/p/a1b2766977cc)
---
**`正常的方法调用`和`performSelector`**
```
两者最终走的流程都是一样的，但是就在写代码时，正常的方法调用，必须有声明，即便没有实现，
也需要有声明，否则Xcode编译报错，因此必须要引入对应的头文件，
而performSelector则可以，直接调用，可以不用声明，所以可以不用引入对应的头文件，可以做到一定程度的解耦。
但是如果没有实现对应的方法的话，最后在运行的时候也是会报错的。
```
[Demo文章]:https://www.jianshu.com/p/d0b4ad86c12b
[NSOperation文章]:https://www.jianshu.com/p/4443d668e931

