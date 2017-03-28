## Ładowanie leniwe (Lazy Loading)

Należy włączyć w konfiguracji Lazy Loading i tworzenie proxy

``` csharp
public MusicStoreContext()
    : base("MusicStoreConnection")
{
    this.Configuration.LazyLoadingEnabled = true;
    this.Configuration.ProxyCreationEnabled = true;
}
```

Navigation Property musi być zdefiniowane jako publiczne i wirtualne

``` csharp
public class Artist : Base
   {
       public int ArtistId { get; set; }
 
       public string FirstName { get; set; }
 
       public string LastName { get; set; }
 
       public virtual ICollection<Album> Albums { get; set; }
   }
```

### Wyłączenie Lazy Loading

``` csharp
public MusicStoreContext()
            : base("MusicStoreConnection")
        {
            this.Configuration.LazyLoadingEnabled = false;
        }
```

Porada: wyłącz Lazy Loading gdy używasz serializacji na przykład podczas pracy z Web Services.
