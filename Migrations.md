## Aktualizacja bazy danych (migracje)

Włączenie migracji 
```
PM> Enable-Migrations
```

Dodanie migracji
```
PM> Add-Migration AddUrlToAlbum
```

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

Uruchomienie migracji podczas uruchamiania aplikacji

``` csharp
Database.SetInitializer(new MigrateDatabaseToLatestVersion<MusicStoreContext, Configuration>());
```

Sprawdzenie czy istnieje bazy danych

``` csharp
context.Database.Exists();
```

Utworzenie procedury składowanej za pomocą migracji

``` sql
WITH    q AS
        (
        SELECT  FolderId
        FROM    dbo.Folders
        WHERE   FolderId = @FolderId
        UNION ALL
        SELECT  tc.FolderId
        FROM    q
        JOIN    dbo.Folders tc
        ON      tc.ParentId = q.FolderId
                
        )
DELETE
FROM    dbo.Folders
OUTPUT  DELETED.*
WHERE   EXISTS
        (
        SELECT  FolderId
        INTERSECT
        SELECT  FolderId
        FROM    q
        )
```


``` csharp
public partial class AddCascadeOnDeleteToFolder : DbMigration
   {
 
       public override void Up()
       {
           this.CreateStoredProcedure("dbo.uspDeleteFolder", 
               p => new { FolderId = p.Int() }, 
               Properties.Resources.DeleteFolder);
       }
       
       public override void Down()
       {
           this.DropStoredProcedure("dbo.uspDeleteFolder");
       }
   }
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