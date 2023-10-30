# 实体定义
实体为纯 POCO，支持可空类型以及枚举类型映射。
```csharp
public enum Gender
{
    Male = 1,
    Female = 2
}
```
```csharp
[TableAttribute("Person")]
public class Person
{
    [Column(IsPrimaryKey = true)]
    public int Id { get; set; }
    [Column(DbType = DbType.String)]
    public string Name { get; set; }
    [Column(DbType = DbType.Int32)]
    public Gender? Gender { get; set; }
    public int? Age { get; set; }
    public int? CityId { get; set; }

    /// <summary>
    /// 更新实体时不更新此字段
    /// </summary>
    [UpdateIgnoreAttribute]
    public DateTime CreateTime { get; set; } = DateTime.Now;
    public DateTime? EditTime { get; set; }

    [NotMapped]
    public string NotMapped { get; set; } //不映射任何字段

    //[Column(IsRowVersion = true)]
    //public int RowVersion { get; set; }

    /* 1:1，注：PersonEx 那边也要做相应的配置 */
    [Navigation("Id")]
    public PersonEx Ex { get; set; }

    /* 1:1，注：City 那边也要做相应的配置 */
    [NavigationAttribute("CityId")]
    public City City { get; set; }
}
```
```csharp
public class PersonEx
{
    /* 1:1，注：Person 那边也要做相应的配置 */
    [Navigation("Id")]
    public Person Owner { get; set; }

    [Column(IsPrimaryKey = true)]
    [NonAutoIncrement]
    public int Id { get; set; }
    public string IdNumber { get; set; }
    public DateTime? BirthDay { get; set; }
}
```
```csharp
public class City
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int ProvinceId { get; set; }

    /* 1:1，注：Province 那边也要做相应的配置 */
    [NavigationAttribute("ProvinceId")]
    public Province Province { get; set; }

    /* 1:N，注：Person 那边也要做相应的配置 */
    [NavigationAttribute]
    public List<Person> Persons { get; set; } = new List<Person>();
}
```
```csharp
public class Province
{
    public int Id { get; set; }
    public string Name { get; set; }

    /* 1:N，注：City 那边也要做相应的配置 */
    [NavigationAttribute]
    public List<City> Cities { get; set; } = new List<City>();
}
```
 
除了使用特性的方式配置映射关系外，还支持 Fluent mapping，详情参考 https://github.com/shuxinqin/Chloe/wiki/Fluent-mapping