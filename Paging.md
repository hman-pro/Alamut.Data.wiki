## Paging infrastructures and extensions in [Alamut.Data](https://www.nuget.org/packages/Alamut.Data) help you to divides the items in discrete pages.

### [Data Structures](https://github.com/SorenZ/Alamut.Data/tree/master/src/Alamut.Data/Paging)  
* [`IPaginatedCriteria`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginatedCriteria.cs)  
provides criteria data-structure as an ipute for Paginated method.  
* [`IPaginated<T>`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginated.cs)  
provides result of `Paginated` method that include the information of Paging and wrapped the return data.  

### [IQueryable Extension Methods](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/QueryablePaginatedExtensions.cs)  
*  `IPaginated<T> ToPaginated<T>(this IQueryable<T> query, IPaginatedCriteria paginatedCriteria)`  
gets an [`IPaginatedCriteria`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginatedCriteria.cs) and return paginated data in [`IPaginated<T>`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginated.cs)  
* ` async Task<IPaginated<T>> ToPaginatedAsync<T>(this IQueryable<T> query, paginatedCriteria)`  
async gets an [`IPaginatedCriteria`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginatedCriteria.cs) and return paginated data in [`IPaginated<T>`](https://github.com/SorenZ/Alamut.Data/blob/master/src/Alamut.Data/Paging/IPaginated.cs)  

### Sample:  
```csharp
IPaginated<Blog> actual = await _dbContext.Blogs.ToPaginatedAsync(new PaginatedCriteria(2, 10));

foreach(var blogItem in actual.Data)
    { Console.WriteLine(blogItem.Id); }
```

It's worth to take a look at test [scenarios](https://github.com/SorenZ/Alamut.Data/blob/master/test/Alamut.Data.Test/PagingTest.cs)