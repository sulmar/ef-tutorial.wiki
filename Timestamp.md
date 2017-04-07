## Konfiguracja z użyciem pola Timestamp

### Annotations

Dodanie właściwości do encji za pomocą atrybutu

~~~ csharp 
public class Artist : Base
    {
        [Timestamp]
        public byte[] RowVersion { get; set; }
    }
~~~

### FluentAPI
Dodanie właściwości do encji za pomocą FluentAPI

~~~ csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
   {
       public ArtistConfiguration()
       {
           Property(p => p.RowVersion)
              .IsConcurrencyToken()
              .IsRowVersion();
       }
   }
~~~

### Wykrywanie

~~~ csharp
private static void ConcurencyTest()
       {
           using (var context = new MusicStoreContext())
           {
               var album = context.Albums.Find(1);
               album.Title = "The EF Blog";
 
               bool saveFailed;
               do
               {
                   saveFailed = false;
 
                   try
                   {
                       context.SaveChanges();
                   }
                   catch (DbUpdateConcurrencyException ex)
                   {
                       saveFailed = true;
 
                       // Update the values of the entity that failed to save from the store 
                       ex.Entries.Single().Reload();
                   }
 
               } while (saveFailed);
           }
       }

~~~