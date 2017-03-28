## Mapowanie operacji CRUD na procedury składowane

``` csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
    {
        public ArtistConfiguration()
        {
            MapToStoredProcedures();
        }
    }

```


## Modyfikacja nazw procedur składowanych


``` csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
    {
        public ArtistConfiguration()
        {
            MapToStoredProcedures(s =>
             {
                 s.Update(u => u.HasName("modify_artist"));
                 s.Delete(d => d.HasName("delete_artist"));
                 s.Insert(i => i.HasName("insert_artist"));
             });
        }
    }
```
