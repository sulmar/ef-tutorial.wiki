# Inicjalizacja bazy danych


### Utwórz bazę danych jeśli nie istnieje
Domyślne zachowanie.Tworzy nową bazę danych jeśli nie istnieje we wskazanym miejscu w konfiguracji. 
Jeśli zmieni się model aplikacja wygeneruje wyjątek.

~~~ csharp

   public MyContext() : base("MyDatabase")
    {
        Database.SetInitializer<MyContext>(new CreateDatabaseIfNotExists<MyContext>());
    }

~~~

### Utwórz bazę danych za każdym razem
Usuwa istniejącą bazę danych i tworzy nową, niezależnie od tego czy się zmienił model. Utracisz wszystkie dane więc uważaj przy aplikacji produkcyjnej :)  To może być przydatne podczas tworzenia testów jednostkowych lub integracyjnych.

~~~ csharp
 public MyContext() : base("MyDatabase")
    {
        Database.SetInitializer<MyContext>(new DropCreateDatabaseAlways<MyContext>());
    }

~~~ 


### Usuń i utwórz bazę danych jeśli zmienił się model

Jeśli zmieni się model klas inicjalizator usuwa istniejącą bazę i utworzy nową. Zatem nie musisz się martwić o zarządzanie strukturami bazy danych gdy twój model klas ulegnie zmianie. Pamiętaj tylko, że utracisz wszystkie dane, więc zastosowanie na produkcji raczej jest mało realne.

~~~ csharp 
   public MyContext() : base("MyDatabase")
    {
        Database.SetInitializer<MyContext>(new DropCreateDatabaseIfModelChanges<MyContext>());
    }

~~~

### Wyłączenie inicjalizatorów

~~~ csharp 
 public MyContext() : base("MyDatabase")
    {
        Database.SetInitializer<MyContext>(null);
     }

~~~

### Użycie pliku konfiguracyjnego

~~~
 <entityFramework>
        <contexts>
           <context type="EFGettingStarted.MyContext, EFGettingStarted">
           <databaseInitializer type="System.Data.Entity.DropCreateDatabaseAlways`1[[EFGettingStarted.MyContext, EFGettingStarted]], EntityFramework" />
           </context>
        </contexts>
    </entityFramework>
~~~




``` csharp
public class MusicStoreContext: DbContext 
{
        
    public MusicStoreContext(): base("MusicStoreConnection") 
    {
        Database.SetInitializer<MusicStoreContext>(new CreateDatabaseIfNotExists<MusicStoreContext>());

        //Database.SetInitializer<MusicStoreContext>(new DropCreateDatabaseIfModelChanges<MusicStoreContext>());
        //Database.SetInitializer<MusicStoreContext>(new DropCreateDatabaseAlways<MusicStoreContext>());
        //Database.SetInitializer<MusicStoreContext>(new SchoolDBInitializer());
    }
    
}
``` 


### Wyłączenie inicjalizatora za pomocą pliku konfiguracyjnego

 <entityFramework>
        <contexts>
            <context type=" EFGettingStarted.EFContext, EFGettingStarted" disableDatabaseInitialization="true">
           </context>
        </contexts>
    </entityFramework>

## Własny inicjalizator bazy danych


-	Custom DB Initializer – własny inicjalizator dostosowany do twoich potrzeb poprzez dziedziczenie jednego z powyższych inicjalizatorów.

``` csharp
public class MyDBInitializer :  CreateDatabaseIfNotExists<MusicStoreContext>
{
    protected override void Seed(MusicStoreContext context)
    {
        base.Seed(context);
    }
} 
```
