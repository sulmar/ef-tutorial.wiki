### Ładowanie zachłanne (Eagerly Loading)

``` csharp
private static void EagerlyLoadingTest()
        {
            using (var context = new MusicStoreContext())
            {
                var albums = context.Albums
                    .Include(p=>p.Artist)
                    .Where(p => p.Price > 10)
                    .ToList();
            }
        }

```