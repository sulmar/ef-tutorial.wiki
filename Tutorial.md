## Instalacja 

```
PM> Install-Package EntityFramework
```

## Utworzenie kontekstu

``` csharp
public class MusicStoreContext : DbContext
   {
       public DbSet<Artist> Artists { get; set; }
       public DbSet<Album> Albums { get; set; }

       public MusicStoreContext()
           : base("MusicStoreConnection")
       {

       }
   }
```

## Konfiguracja połączenia do bazy danych

Entity Framework znajduje połączenie w oparciu o plik konfiguracyjny app.config lub web.config zależnie od typu aplikacji.
Wpis powinien znajdować się w kolekcji connectionstrings.

Przykładowy connection string do bazy danych LocalDb
```
<connectionStrings>
    <add name="MyConnection" 
         connectionString="Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=HelpDeskDb;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=True;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"
     providerName="System.Data.SqlClient" />    
  </connectionStrings>
```


## Zasada wyszukiwania połączenia do bazy danych
 1. Szuka wpisu o nazwie podanej w konstruktorze DbContext. Jeśli nie znajdzie przechodzi do kolejnego kroku.
 2. Szuka wpisu o nazwie klasy kontekstu.
 3. Szuka instancji SQL Express
 4. Szuka bazy danych LocalDb. Zależnie od wersji adres wygląda następująco (localdb)\projectsV13
 5. Szuka bazy danych LocalDb o adresie (localdb)\mssqllocaldb

## Wyświetlenie informacji o połączeniu

``` csharp
public MusicStoreContext()
{
    Console.WriteLine(this.Database.Connection.ConnectionString);
}
```
