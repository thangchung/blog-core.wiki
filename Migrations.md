- **Access Control module**

```
cd <your path>\src\Modules\AccessControlContext\BlogCore.AccessControl.Migrator
```

```
dotnet ef migrations add InitialIdentityServerPersistedGrantDbMigration -c PersistedGrantDbContext -o Migrations/PersistedGrantDb
```

```
dotnet ef migrations add InitialIdentityServerConfigurationDbMigration -c ConfigurationDbContext -o Migrations/ConfigurationDb
```

```
dotnet ef migrations add InitDatabase -c IdentityServerDbContext -o Migrations/IdentityDb
```

```
dotnet run
```

- **Blog module**

```
cd <your path>\src\Modules\BlogContext\BlogCore.Blog.Migrator
```

```
dotnet ef migrations add InitDatabase -c BlogDbContext
```

```
dotnet run
```

- **Post module**

```
cd <your path>\src\Modules\PostContext\BlogCore.Post.Migrator
```

```
dotnet ef migrations add InitDatabase -c PostDbContext
```

```
dotnet run
```