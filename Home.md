## SmartRepository
Lightweight implementation of Repository pattern with the help of auto-mapper

***

### Installation (based on Entity Framework provider)

You should install [Alamut.Data.EF with NuGet](https://www.nuget.org/packages/Alamut.Data.Ef):

    Install-Package Alamut.Data.EF
    
Or via the .NET Core command-line interface:

    dotnet add package Alamut.Data.EF 


### Setup
in [Startup](https://github.com/SorenZ/Alamut.Data/blob/master/sample/Alamut.Data.EF.Sample/Startup.cs) file register the generic repository:

```csharp
services.AddScoped(typeof(Alamut.Data.Repository.ISmartRepository<>), typeof(Alamut.Data.EF.SmartRepository<>));
```

**Methods:**
* `Task<TDto> Get<TDto>(Expression<Func<TEntity, bool>> predicate)`  
gets an item (mapped to provided TDto) filter by provided predicate 
```csharp
BlogDto result = await _blogRepository.Get<BlogDto>(q => q.Id == id);
```   
* `Task<List<TDto>> GetAll<TDto>()`  
gets all items (mapped to provided TDto)  
```csharp
List<BlogDto> result = await _blogRepository.GetAll<BlogDto>();
```  