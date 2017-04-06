## Opis
Wszystkie podklasy przechowywane są w jednej tabeli. Tabela posiada dodatkową kolumnę Discriminator na podstawie której rozróżniany jest typ klasy.

![](https://aspblogs.blob.core.windows.net/media/manavi/03/BillingModel.jpg)

![](https://aspblogs.blob.core.windows.net/media/manavi/03/TPHSchema.jpg)

## Zmiana typu kolumny Discriminator za pomocą FluentAPI

~~~ csharp
protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Entity<BillingDetail>()
                .Map<BankAccount>(m => m.Requires("BillingDetailType").HasValue("BA"))
                .Map<CreditCard>(m => m.Requires("BillingDetailType").HasValue("CC"));
}
~~~ 

W przypadku zmiany mapowania w istniejącej bazie danych warto zastosować migrację, która przeniesie informacje z pola Distriminator do nowego pola.

~~~ csharp

 public partial class AddVehicleTypeToVehicle : DbMigration
    {
        public override void Up()
        {
            AddColumn("alt.Vehicles", "VehicleType", c => c.String(nullable: false, maxLength: 128));

            Sql("UPDATE alt.Vehicles SET VehicleType = left(Discriminator, 1)");

            DropColumn("alt.Vehicles", "Discriminator");
        }
        
        public override void Down()
        {
            AddColumn("alt.Vehicles", "Discriminator", c => c.String(nullable: false, maxLength: 128));

            Sql("UPDATE alt.Vehicles SET Discriminator = case VehicleType when 'S' then 'Scooter' when 'B' then 'Bike' end");

            DropColumn("alt.Vehicles", "VehicleType");
        }
    }
~~~

