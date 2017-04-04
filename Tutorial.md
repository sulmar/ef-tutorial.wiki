## Instalacja 

```
PM> Install-Package EntityFramework
```

## Utworzenie kontekstu

``` csharp
public class MusicStoreContext : DbContext
   {
       public DbSet<Artist> Artists { get; set; }
       public DbSet<Album> Albums { get; set; }

       public MusicStoreContext()
           : base("MusicStoreConnection")
       {

       }
   }
```
