## Inicjalizacja bazy danych

- **CreateDatabaseIfNotExists**
Domyślny inicjalizator. Jak nazwa wskazuje tworzy nową bazę danych jeśli nie istnieje we wskazanym miejscu w konfiguracji. Jeśli zmieni się model klas i uruchomimy aplikację wówczas będzie wygenerowany wyjątek.

- **DropCreateDatabaseIfModelChanges**
Jeśli zmieni się model klas inicjalizator usuwa istniejącą bazę i utworzy nową. Zatem nie musisz się martwić o zarządzanie strukturami bazy danych gdy twój model klas ulegnie zmianie, ale utracisz dane.

- **DropCreateDatabaseAlways**
inicjalizator usuwa istniejącą bazę danych za każdym razem gdy uruchomisz aplikację, niezależnie od tego czy się zmienił model klas. To może być pomocne jeśli chcesz mieć świeżą bazę danych za każdym razem gdy uruchomiasz aplikację, na przykład podczas programowania.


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
