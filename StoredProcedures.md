## Uruchomienie procedury składowanej i przekazanie parametrów

``` csharp
using (var
 context = new VidiaContext())
           {
               var folderIdParameter = new System.Data.SqlClient.SqlParameter("@FolderId", folderId);
 
               await context.Database.ExecuteSqlCommandAsync("uspDeleteFolder @FolderId", folderIdParameter);
           }

```


## Uruchomienie procedury składowanej z parametrami i zwrócenie wyników

``` csharp
using(var context = new DatabaseContext())
    {
            var clientIdParameter = new SqlParameter("@ClientId", 4);

            var result = context.Database
                .SqlQuery<ResultForCampaign>("GetResultsForCampaign @ClientId", clientIdParameter)
                .ToList();
    }

```
