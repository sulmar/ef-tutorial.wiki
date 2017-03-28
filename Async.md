## Operacje asynchronicznie

### Zapis danych

``` csharp
private static async Task SaveAlbumsAsyncTest()
       {
           using (var context = new MusicStoreContext())
           {
               var album = new Album();
               context.Add(album);
               await context.SaveChangesAsync();
           }
       }

```

### Pobieranie danych

``` csharp
private static async Task GetAlbumsAsyncTest()
       {
           using (var context = new MusicStoreContext())
           {
               var albums = await context.Albums.ToListAsync();
 
               foreach (var album in albums)
               {
                   Console.WriteLine(album.Title);
               }
           }
       }

```