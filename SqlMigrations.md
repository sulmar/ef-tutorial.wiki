

## Uruchomienie SQL


~~~ csharp
Sql("ALTER DATABASE CURRENT SET READ_COMMITTED_SNAPSHOT OFF WITH NO_WAIT", suppressTransaction: true);
~~~


### Utworzenie procedury składowanej za pomocą migracji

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

