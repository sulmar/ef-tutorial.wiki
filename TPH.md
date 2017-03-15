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