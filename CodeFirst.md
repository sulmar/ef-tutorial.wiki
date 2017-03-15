## Code First
- Generowanie  bazy danych na podstawie klas
- Generowanie modelu na podstawie istniejącej bazy danych

## Opis

### Utworzenie  modelu

``` csharp
public class Artist : Base
    {
        public int ArtistId { get; set; }
        
        public string FirstName { get; set; }
 
        public string LastName { get; set; }
    }

public enum AlbumType
{
	LP,
	SG
}

public class Album : Base
   {
       public int AlbumId { get; set; }
 
       public string Title { get; set; }
 
       public decimal Price { get; set; }
 
       public Artist Artist { get; set; }

       public AlbumType AlbumType { get; set; }

   }
```

### Utworzenie kontekstu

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