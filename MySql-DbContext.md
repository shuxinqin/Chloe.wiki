# 创建 DbContext
对于 MySql 数据库，需要安装 **Install-Package Chloe.MySql** 以及 **MySql 的驱动**，然后使用 Chloe.MySql.MySqlContext 创建上下文实例。**注意：DbContext 实例非线程安全，一定要避免多线程同时使用同一个 DbContext 对象。同时，用完务必要将 DbContext 释放。**

创建 MySqlContext：
```csharp
MySqlContext context = new MySqlContext(() =>
{
    IDbConnection conn = new MySqlConnection("Your connection string");  //需要自己引入数据库驱动包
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
        MySqlContext context = new MySqlContext(() =>
        {
            IDbConnection conn = new MySqlConnection("Your connection string");  //需要自己引入数据库驱动包
            return conn;
        });

        return context;
    });
   
    //...
}
```