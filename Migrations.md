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

Aktualizacja bazy danych do najnowszej migracji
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


