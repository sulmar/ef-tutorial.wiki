## Aktualizacja bazy danych (migracje)

### Włączenie migracji 
```
PM> Enable-Migrations
```

### Utworzenie migracji
```
PM> Add-Migration AddUrlToAlbum
```


### Aktualizacja bazy danych

Aktualizacja bazy danych
```
Update-Database
```

Wygenerowanie skryptu aktualizacji bazy danych
```
Update-Database -Script
```

Aktualizacja bazy danych do określonej migracji 
```
Update-Database -TargetMigration: AddUrlToAlbum
```

Aktualizacja bazy danych pomiędzy migracjami

```
Update-Database -SourceMigration: $InitialDatabase -TargetMigration: AddUrlToAlbum 
```


### Inicjalizacja danych

Migrations/Configuration.c

``` csharp
protected override void Seed(Altkom.Music.DAL.MusicStoreContext context)
       {
           
               context.Artists.AddOrUpdate(
                 p => p.LastName,
                 new Artist { LastName = "Prince" },
                 new Artist { LastName = "Jackson" }
                 
               );
           
       }
```