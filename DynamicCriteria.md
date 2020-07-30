## Dynamic extensions in [Alamut.Data](https://www.nuget.org/packages/Alamut.Data) help you to filter and sort an IQuaryable data provider.  

* Filtering   
`_dbContext.Blogs.Filter("Id == @0", 1)`  

* Sorting  
`_dbContext.Blogs.Sort("Id desc")`

* [DynamicCriteria](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/NoSql/DynamicCriteriaExtensions.cs)  
```csharp
_dbContext.Blogs.ApplyCriteria(new DynamicCriteria
{
 Sorts = "Id desc",
 FilterClause = "Id > @0",
 FilterParameters = new object[] {10}
})
```

* [DynamicPaginatedCriteria](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/NoSql/DynamicPaginatedCriteria.cs)
```csharp
var criteria = new DynamicPaginatedCriteria
{
    Sorts = "Id desc",
    FilterClause = "Id > @0",
    FilterParameters = new object[] {10},
    CurrentPage = 2, 
    PageSize = 3
};
_dbContext.Blogs.ToPaginated(criteria);
```





It's worth to take a look at test [scenarios](https://github.com/SorenZ/Alamut.Data/blob/master/test/Alamut.Data.Test/DynamicCriteriaTest.cs)

