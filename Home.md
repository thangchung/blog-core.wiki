- https://buttercms.com/docs/api-client/dotnet
- https://github.com/rla/blog-core
- https://github.com/ahmadassaf/blog-core
- List of functions for Repository at [here](https://www.codeproject.com/Articles/1179403/Developing-back-ends-with-Enterlib-NET-and-WebAPI) 

```csharp
    public interface IRepository<TEntity> : IDisposable
            where TEntity : class        
    {
        bool IsDisposed { get; }
    
        TEntity Find(params object[] keyValues);

        TEntity Find(Expression<Func<TEntity, bool>> filter, 
                     Expression<Func<TEntity, object>>[] include = null);
    
        Task<TEntity> FindAsync(Expression<Func<TEntity, bool>> filter,
                                Expression<Func<TEntity, object>>[] include = null);
    
        IQueryable<TEntity> Query(Expression<Func<TEntity, object>>[] include = null);
    
        TEntity Create();
    
        TEntity Create(TEntity value);        
    
        bool Update(TEntity value);
    
        void Delete(TEntity value);
    
        void Delete(IEnumerable<TEntity>entities);
    
        void Reset(TEntity value);
    
        Task ResetAsync(TEntity value);
      
    }
```

### Sample requirements
- [Frontend Specs, Backend specs and project overview](https://github.com/gothinkster/realworld/tree/master/spec)
- [Swagger API spec](https://github.com/gothinkster/realworld/tree/master/api)

### Deployment
- [HTTPS in ASP.NET Core from Scratch](http://www.blinkingcaret.com/2017/03/01/https-asp-net-core/)

