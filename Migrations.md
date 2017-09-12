## Aktualizacja bazy danych (migracje)


### Instalacja 
```
PM> Install-Package Microsoft.EntityFrameworkCore.Tools.DotNet
```

### Dodanie migracji
```
PM> Add-Migration InitialMigration
```

### Usunięcie ostatniej migracji
```
PM> remove-migration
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


