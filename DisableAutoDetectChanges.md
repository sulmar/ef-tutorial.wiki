## Wyłączenie automatycznego wykrywania zmian
https://msdn.microsoft.com/en-us/data/jj556205

``` csharp
private static void DisableAutoDetectChanges()
        {
            using (var context = new MusicStoreContext())
            {
                try
                {
                    context.Configuration.AutoDetectChangesEnabled = false;
 
                    foreach (var album in context.Albums)
                    {
                        album.Price = 1.0m;
                    }
                }
                finally
                {
                    context.Configuration.AutoDetectChangesEnabled = true;
                }
 
                context.ChangeTracker.DetectChanges();
            }
        }  
```

