## Uruchomienie zapytania SQL (fire and forgot) 

``` csharp
private static void SQLTest()
        {
            var sql = "update Price = 99 from dbo.Albums where AlbumId=1";
 
            using (var context = new MusicStoreContext())
            {
                context.Database.ExecuteSqlCommand(sql);
            }
        }
```

## Przekazywanie parametrów

``` csharp

var albumId = 100;

using (var context = new VidiaContext())
           {
               var albumIdParameter = new System.Data.SqlClient.SqlParameter("@AlbumId", albumId);
 
               await context.Database.ExecuteSqlCommand("update Price = 99 from dbo.Albums where AlbumId = @AlbumId", albumIdParameter);
           }

```

Porada: treść zapytań SQL przenieś do zasobów (resources) aplikacji