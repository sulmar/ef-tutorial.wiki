## Migracje z kodu

### Uruchomienie migracji podczas uruchamiania aplikacji

``` csharp
Database.SetInitializer(new MigrateDatabaseToLatestVersion<MusicStoreContext, Configuration>());
```

### Sprawdzenie czy istnieje bazy danych

``` csharp
context.Database.Exists();
```
