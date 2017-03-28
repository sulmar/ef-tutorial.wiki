## Ładowanie zachłanne (Eagerly Loading)

### Ładowanie powiązanej właściwości (Navigation Property)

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

## Ładowanie zagnieżdżonych encji

``` csharp

 using (var context = new RentContext())
            {
                var rentals = context.Rentals
                    .Include("Bike.Owner")
                    .Include(p => p.Bike).Select(b => b.Rentee).Include(b => b.Address);
                    .Include("Bike.Components")                   
                    .ToList();
            }

```
