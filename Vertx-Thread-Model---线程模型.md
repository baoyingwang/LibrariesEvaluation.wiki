# Introduction

Vertx线程模型在官方文档，以及多个blog中都有总结, 如
* http://colobu.com/2016/03/31/vertx-thread-model/ Vert.x 线程模型揭秘 bt 鸟窝 2016年03月31日
* https://teivah.io/blog/vertx-understanding-core-concepts/
* https://stackoverflow.com/questions/40746494/vertx-threading-model

这里，我想从使用角度描述一下，以避免写代码时导致线程问题。

# 先看如下几行代码,想一想它的输出是什么以及为什么

```
public static void main (String[] args) throws java.lang.Exception
{
	Vertx vertx = Vertx.vertx();
	
	vertx.runOnContext((v)->{
		System.out.println("thread:" + Thread.currentThread());
	});
	
	vertx.runOnContext((v)->{
		System.out.println("thread:" + Thread.currentThread());
	 });

}
```

测试输出
```
thread:Thread[vert.x-eventloop-thread-0,5,main]
thread:Thread[vert.x-eventloop-thread-1,5,main]
```

解释：
1. 一般在我们的代码中(可能)很少使用runOnContext，但是理解了它对于我们深入理解vertx线程模型非常有帮助
2. 上面的代码中，我们看到两个方法在不同的另个eventloop中调用。原因就是两者分别属于不同的两个context. 在runOnContext的时候，vertx会检查当前线程是否为eventloop线程(这里不是，而是main线程)；如果是，则重用eventloop线程和相关的context；如果不是，则创建新的context并link下一个eventloop线程(round robbin). 上面代码中，因为不是evenloop线程而为main线程，所以两次调用创建了两个conext分别关联两个不同的eventloop线程。
3. 如何改造上面代码使他们在同一个线程中使用呢？ 
```
Vertx vertx = Vertx.vertx();
Context context = vertx.getOrCreateContext();

context.runOnContext((v)->{
	System.out.println("thread:" + Thread.currentThread());
});
context.runOnContext((v)->{
	System.out.println("thread:" + Thread.currentThread());
});
```
测试输出：
```
thread:Thread[vert.x-eventloop-thread-0,5,main]
thread:Thread[vert.x-eventloop-thread-0,5,main]
```

# 扩展到schedule到程序的线程，以下代码将在哪个线程中执行呢
```
_vertx.setPeriodic(_snapshotRequestIntervalInSecond * 1000, id ->{
	for(String symbol: _engine._symbols){
		_engine.addOrdBookRequest(new MarketDataMessage.AggregatedOrderBookRequest(String.valueOf(System.nanoTime()), symbol,5));
		_engine.addOrdBookRequest(new MarketDataMessage.DetailOrderBookRequest(String.valueOf(System.nanoTime()), symbol,5));
	}
});
```


