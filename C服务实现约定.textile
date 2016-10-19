实现的CService的约定，XX模块

动态库必须包含的符号：
    XX_init    ：初始化XX服务

动态库可选包含如下符号：
    XX_create  ：创建XX服务实例
    XX_release ：释放XX服务实例
    XX_signal  ：XX服务信号处理器