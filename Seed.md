## Inicjalizacja danych

Migrations/Configuration.c

``` csharp
protected override void Seed(MyContext context)
       {
           
               context.Customers.AddOrUpdate(
                 p => p.LastName,
                 new Customer { LastName = "Prince" },
                 new Customer { LastName = "Jackson" }
                 
               );
           
       }
```