 ## 一、BeanPostProcessor 

 1. 重写方法postProcessBeforeInitialization 调用初始化方法之前执行

 2. 重写方法postProcessAfterInitialization 调用初始化方法之后执行

## 二、实现这两个接口可以实现指定对象销毁的方法和属性设置后的InitializingBean, DisposableBean
1. destroy 销毁方法
2. afterPropertiesSet 对象所有的属性值赋值完之后执行
## 三、方法上使用@PostConstruct 注解可以实现指定初始化方法
## 四、方法上使用@@PreDestroy 注解可以实现指定销毁方法
## 五、InstantiationAwareBeanPostProcessor 
1.postProcessBeforeInstantiation 对象实例化执行构造方法之前执行
2.postProcessAfterInstantiation 对象实例化执行构造方法之后执行
## 六、ApplicationListener 事件监听
1. onApplicationEvent 获取消息事件
## 七、BeanDefinitionRegistryPostProcessor
1.postProcessBeanDefinitionRegistry 在所有的beandefinition 加载完之后执行，可以手动添加beandefinition，也可以删除beandefinition
2.postProcessBeanFactory 所有的beandefinition修改之后触发，包括1.中执行完之后再执行
## 八、BeanFactoryPostProcessor
1. 触发时机是在所有的bean定义已经加载完毕，但是在beandefinition实例化之前执行，可以用来修改beandefinition的属性，例如设置初始化时采用懒加载




