## Data Annotations

Konfiguracja pól za pomocą atrybutów

``` csharp
public class Artist : Base
    {
        [Key]
        public int ArtistId { get; set; }
 
        [MaxLength(50)]
        public string FirstName { get; set; }
 
        [Required]
        public string LastName { get; set; }
    }
```

Dostowanie nazwy tabeli

``` csharp
[Table("artists")]
    public class Artist : Base
    {
        public int ArtistId { get; set; }
        
        public string FirstName { get; set; }
 
        public string LastName { get; set; }
    }
```