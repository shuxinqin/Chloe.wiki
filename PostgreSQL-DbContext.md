# 创建 DbContext
对于 PostgreSQL 数据库，需要安装 **Install-Package Chloe.PostgreSQL** 以及 **PostgreSQL 的驱动**，然后使用 Chloe.PostgreSQL.PostgreSQLContext 创建上下文实例。**注意：DbContext 实例非线程安全，一定要避免多线程同时使用同一个 DbContext 对象。同时，用完务必要将 DbContext 释放。**

因为框架本身需要与具体的数据库驱动解耦，所以 PostgreSQLContext 构造函数需要一个 IDbConnectionFactory 的参数，IDbConnectionFactory 接口只有一个 CreateConnection() 方法，必须先建个类，实现 CreateConnection 方法。
```csharp
public class PostgreSQLConnectionFactory : IDbConnectionFactory
{
    string _connString = null;
    public PostgreSQLConnectionFactory(string connString)
    {
        this._connString = connString;
    }
    public IDbConnection CreateConnection()
    {
        NpgsqlConnection conn = new NpgsqlConnection(this._connString);
        return conn;
    }
}
```
接下来就可以创建 PostgreSQLContext：
```csharp
string connString = "Your connection string";
PostgreSQLContext context = new PostgreSQLContext(new PostgreSQLConnectionFactory(connString));
```
PostgreSQLContext 生成 sql 语句时**默认将表名和字段转成小写形式**，如需要修改该默认设置，操作如下：
```csharp
context.ConvertToLowercase = false;
```
ASP.NET CORE 配置 Service：
```csharp
public void ConfigureServices(IServiceCollection services)
{
    //...
	
    services.AddScoped<Chloe.IDbContext>((serviceProvider) =>
    {
        return new Chloe.PostgreSQL.PostgreSQLContext(new PostgreSQLConnectionFactory("Your connection string"));
    });
   
    //...
}
```