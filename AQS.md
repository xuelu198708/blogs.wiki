#### 实现架构
* volatile 
* cas 
* queue

![AQS](https://github.com/xuelu198708/blogs/blob/master/AQS.png)

#### 子类需实现的方法
* tryAcquire
* tryRelease
* tryAcquireShared
* tryReleaseShared
* isHeldExclusively