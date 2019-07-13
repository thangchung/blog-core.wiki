### Brainstorm
New name for AdminLTE on Blazor should be `BladminLTE`

### Sample projects

- https://buttercms.com/docs/api-client/dotnet
- https://github.com/rla/blog-core
- https://github.com/ahmadassaf/blog-core

### Reactive snippet

- [Customise the ActionResult for returning IObservable](https://github.com/blooksa/RxWebApp)
- [C# port of Netflix Rx video example](https://gist.github.com/rbirkby/78d6c952aec44ff6e43e)

```csharp
public IObservable<dynamic> GetVideoGridForDisplay(int userId)
{
    return GetListOfLists(userId).SelectMany(list =>
    {
        return list.Videos()
            .Take(10)
            .SelectMany(video =>
            {
                var m = video.Metadata().Select(md => new { title = md["title"], length = md["duration"] });
                var b = video.Bookmark(userId).Select(bookmark => bookmark);
                var r = video.Rating(userId).Select(rating => new
                {
                    actual = rating.ActualStarRating(),
                    average = rating.AverageStarRating(),
                    predicted = rating.PredictedStarRating()
                });

                return Observable.Zip(m, b, r, (metadata, bookmark, rating) =>
                {
                    return new
                    {
                        id = video.VideoId,
                        metadata.title,
                        metadata.length,
                        bookmark,
                        rating
                    };
                });
            });
    });
}
```

```csharp
// https://dzone.com/articles/5-things-to-know-about-reactive-programming
manager.getCampaignById(id)
  .flatMap(campaign ->
    manager.getCartsForCampaign(campaign)
      .flatMap(list -> {
        Single<List<Product>> products = manager.getProducts(campaign);
        Single<List<UserCommand>> carts = manager.getCarts(campaign);
        return products.zipWith(carts, 
            (p, c) -> new CampaignModel(campaign, p, c));
      })
     .flatMap(model -> template
        .rxRender(rc, "templates/fruits/campaign.thl.html")
        .map(Buffer::toString))
    )
    .subscribe(
      content -> rc.response().end(content),
     err -> {
      log.error("Unable to render campaign view", err);
      getAllCampaigns(rc);
    }
);
```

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

- Add version for the Assembly

```csharp
// reference at https://github.com/GaProgMan/dwCheckApi/blob/master/dwCheckApi/Controllers/VersionController.cs
Assembly.GetEntryAssembly()
.GetCustomAttribute<AssemblyInformationalVersionAttribute>()
.InformationalVersion;
```

### Sample requirements
- [Frontend Specs, Backend specs and project overview](https://github.com/gothinkster/realworld/tree/master/spec)
- [Swagger API spec](https://github.com/gothinkster/realworld/tree/master/api)

### Deployment
- [HTTPS in ASP.NET Core from Scratch](http://www.blinkingcaret.com/2017/03/01/https-asp-net-core/)

### Testing
- [locust](http://locust.io/) - An open source load testing tool, and we have the advanced example at https://github.com/microservices-demo/load-test

### Clean Architecture overview

- [Better Software Design with Clean Architecture](https://fullstackmark.com/post/11/better-software-design-with-clean-architecture)

![](http://i.imgur.com/WkBAATy.png)
