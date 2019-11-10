### This class provide a lightweight generic repository pattern 
* Support composite key (multiple Ids)  entities
* Not restricted to a specific interface for Entity and Key

***

### Installation (based on Entity Framework provider) (other providers)  

You should install [Alamut.Data.EF with NuGet](https://www.nuget.org/packages/Alamut.Data.Ef):

    Install-Package Alamut.Data.EF
    
Or via the .NET Core command-line interface:

    dotnet add package Alamut.Data.EF 


### Setup
in [Startup](https://github.com/SorenZ/Alamut.Data/blob/master/sample/Alamut.Data.EF.Sample/Startup.cs) file register the generic repository:

```csharp
services.AddScoped(typeof(Alamut.Data.Repository.IRepository<>), typeof(Alamut.Data.EF.Repository<>));
```
**Methods:**
* `Task<TEntity> GetById(params object[] id)`  
gets an Entity by id 
```csharp
Blog result = await _blogRepository.GetById(id);
```   
  
* `Task<IPaginated<TEntity>> GetPaginated(IPaginatedCriteria criteria = null)`  
gets a list of Entities in Paginated data-type filtered by provided criteria or default  
```csharp
IPaginated<Blog> actual = await _blogRepository.GetPaginated(new PaginatedCriteria(2, 10));
```   

  
* `void Add(TEntity entity)`  
adds an Entity to the current context  
```csharp
var blog = new Blog
{
    Url = "https://github.com/SorenZ/Alamut.DotNet",
    Rating = 5
};
// act
_blogRepository.Add(blog);
```   

* `void AddRange(IEnumerable<TEntity> entities)`  
adds a list of Entities to the current Context
```csharp
var blogs= new[]
{
    new Blog
    {
        Url = "https://github.com/SorenZ/Alamut.Data",
        Rating = 5
    },
    new Blog
    {
        Url = "https://github.com/SorenZ/Alamut.AspNet",
        Rating = 4
    }
};
// act
repository.AddRange(blogs);
```   
  
* `void Update(TEntity entity)`  
updates an Entity in the current Context (attached and unattached entities)
```csharp
var blog = new Blog
{
    Id = entity.Id,
    Rating = 10,
    Posts = null,
};
// act
repository.Update(blog);
```   





