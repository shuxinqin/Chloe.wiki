# 创建 DbContext
对于达梦数据库，需要安装 **Install-Package Chloe.Dameng** 以及 **Dameng 的驱动**，然后使用 Chloe.Dameng.DamengContext 创建上下文实例。**注意：DbContext 实例非线程安全，一定要避免多线程同时使用同一个 DbContext 对象。同时，用完务必要将 DbContext 释放。**

创建 DamengContext：
```csharp
DamengContext context = new DamengContext(() =>
{
    IDbConnection conn = new DmConnection("Your connection string");  //需要自己引入数据库驱动
    return conn;
});
```

ASP.NET CORE 配置 Service：
```csharp
public void ConfigureServices(IServiceCollection services)
{
    //...
	
    services.AddScoped<Chloe.IDbContext>((serviceProvider) =>
    {
        DamengContext context = new DamengContext(() =>
        {
            IDbConnection conn = new DmConnection("Your connection string");  //需要自己引入数据库驱动
            return conn;
        });

        return context;
    });
   
    //...
}
```