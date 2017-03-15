## Konfiguracja bez pola Timestamp


### Annotations

Dodanie właściwości do encji za pomocą atrybutu

~~~ csharp
public class Artist : Base
   {
       public int ArtistId { get; set; }
 
       [ConcurrencyCheck]
       public string FirstName { get; set; }
 
       public string LastName { get; set; }
   }
~~~


### FluentAPI

Dodanie właściwości do encji za pomocą FluentAPI

~~~ csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
    {
        public ArtistConfiguration()
        {
            Property(p => p.FirstName)
                .IsConcurrencyToken();
        }
    }
~~~


### Wykrywanie

~~~ csharp

private static void ConcurencyTest()
       {
           using (var context = new MusicStoreContext())
           {
               var artist = context.Artists.Find(1);
               artist.FirstName = "Prince";
 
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
 
                       ex.Entries.Single().Reload();
                   }
 
               } while (saveFailed);
           }
       }
~~~