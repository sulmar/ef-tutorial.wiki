

## Uruchomienie SQL

~~~ csharp
Sql("ALTER DATABASE CURRENT SET READ_COMMITTED_SNAPSHOT OFF WITH NO_WAIT", suppressTransaction: true);
~~~


## Uruchomienie skryptu SQL

1. Utwórz folder Scripts

2. Utwórz w folderze Scripts plik SQL

~~~ sql
CREATE TRIGGER OnDeleteMeasurementDetail
    ON [dbo].[MeasurementDetails]
    FOR DELETE
AS
DELETE [dbo].[Samples]  FROM [dbo].[Samples] 
INNER JOIN deleted ON [dbo].[Samples].name = deleted.SamplesFilename
~~~

3. Ustaw **Build Action** na **Embedded Resource**

4. Utwórz migrację

~~~ csharp 

    public partial class AddTriggerOnDeleteMeasurementDetails : DbMigration
    {
        public override void Up()
        {
            SqlResource("Alitec.Vidia.DAL.Scripts.201609301218380_AddTriggerOnDeleteMeasurementDetails_Up.sql", suppressTransaction: true);
        }
        
        public override void Down()
        {
            Sql("IF OBJECT_ID ('[OnDeleteMeasurementDetail]', 'TR') IS NOT NULL DROP TRIGGER OnDeleteMeasurementDetail");
        }
    }

~~~


## Utworzenie procedury składowanej


1. Utwórz w zasobach plik DeleteFolder


2. Wprowadź treść procedury składowanej

uwaga: pomijamy nagłówek, wprodzamy tylko treść pomiędzy begin i end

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

3. Utwórz migrację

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

