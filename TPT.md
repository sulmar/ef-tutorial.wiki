# TPT (Table Per Type)

## Opis
Tabele podklas zawierają tylko te kolumny, których właściwości nie są dziedziczone. Podstawową zaletą jest to, że schemat bazy danych jest znormalizowany.

~~~ csharp 
protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Entity<BankAccount>().ToTable("BankAccounts");
    modelBuilder.Entity<CreditCard>().ToTable("CreditCards");
}

~~~ 