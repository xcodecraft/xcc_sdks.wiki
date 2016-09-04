Hydra 是基于beanstalk 的异常事件总线

部署成功检测

运行hping 指令
```
hping
0  Hydra ping ---- ------------------ 0 use  (0) sec
1  Hydra ping ---- ------------------ 1 use  (1) sec
2  Hydra ping ---- ------------------ 2 use  (1) sec
3  Hydra ping ---- ------------------ 3 use  (1) sec
4  Hydra ping ---- ------------------ 4 use  (1) sec
```

产生事件

``` php
Hydra::trigger($topic, $data, $tag=null,$delay=0,$ttl=60);
例如：
Hydra::trigger("echo","pylon is good") ;
```

订阅
```php
$consumer = new HydraSvc();
$consumer->subscribe("echo","demo",new ConsumeDemo);
```

```php
class ConsumeDemo implements HydraConsume
{
    public function consume(HydraDTO $dto)
    {
        echo "-----------------\n" ;
        echo $dto->name  ;
        echo " " ;
        echo $dto->data ;
        echo "\n" ;
        return true ;

    }
    public function needStop($job)
    {
        if(!$job) return true ;
        return false ;
    }
}
```

取消订阅
``` php
$consumer->unsubscribe("echo","demo");
```