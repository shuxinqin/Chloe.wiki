# 同时使用多库
**1. 建立不同的上下文接口**
```csharp
public interface IDbContextA : IDbContext
{

}
public interface IDbContextB : IDbContext
{

}

public class DbContextA : MsSqlContext, IDbContextA
{
    public DbContextA(string connString) : base(connString)
    {

    }
}
public class DbContextB : MsSqlContext, IDbContextB
{
    public DbContextB(string connString) : base(connString)
    {

    }
}
```
**2. 注入 IOC**
```csharp
public static class ServiceCollectionExtensions1
{
    public static IServiceCollection AddDatabase(this IServiceCollection services)
    {
        services.AddScoped<IDbContextA>(a =>
        {
            return new DbContextA("connection string");
        });

        services.AddScoped<IDbContextB>(a =>
        {
            return new DbContextB("connection string");
        });

        services.AddScoped<YourRepository>();

        return services;
    }
}
```
**3. 使用**
```csharp
public class YourRepository
{
    IDbContextA _dbContextA;
    IDbContextB _dbContextB;
    public YourRepository(IDbContextA dbContextA, IDbContextB dbContextB)
    {
        this._dbContextA = dbContextA;
        this._dbContextB = dbContextB;
    }
}
```