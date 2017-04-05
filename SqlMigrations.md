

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

~~~ csharp

public override void Up() 
{
  CreateStoredProcedure(
    "MyStoredProcedure",
    p => new
    {
        id = p.Int()
    },
    @"SELECT some-data FROM my-table WHERE id = @id"
  );
}

public override void Down() 
{
  DropStoredProcedure("MyStoredProcedure");
}

```

