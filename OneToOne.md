# Relacja Jeden-do-jeden

## Podstawowy model

~~~ csharp 

  public class Employee
    {
        public int EmployeeId { get; set; }
        public string Name { get; set; }

        public EmployeePhoto Photo { get; set; }
    }

 public class EmployeePhoto
    {
        public int EmployeeId { get; set; }

        public byte[] Photo { get; set; }

        public string Caption { get; set; }

        public Employee PhotoOf { get; set; }

    }
~~~

## Domyślna konwencja

Trudno jest określić, która encja jest zależna od której więc nie jest możliwe utworzenie domyślnej konwencji.
Trzeba użyć konfiguracji.



## Fluent API

Konfiguracja

~~~ csharp 
 modelBuilder.Entity<EmployeePhoto>()
                .HasKey(p=>p.EmployeeId)
                .HasRequired(p => p.PhotoOf)
                .WithOptional(p => p.Photo);
~~~

Struktura bazy danych

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/97cdced6-b262-44b6-b9ed-7a58a2454786/2017-04-04_1423.png)


Pracownik nie może zostać usunięty jeśli istnieje zdjęcie.


Dodanie zdjęcia do bazy danych

~~~ csharp 

var filename = @"marcin.jpg";

            var photo = File.ReadAllBytes(filename);

           
            var employee = new Employee
            {
                Name = "Marcin",
                Photo = new EmployeePhoto
               {
                   Caption = "Zdjęcie",
                   Photo = photo,
               },

           };

            using (var context = new MyContext())
            {
                context.Employees.Add(employee);

                context.SaveChanges();
            }

~~~


## Usuwanie powiązanej encji

Jeśli chcemy usunąć wraz pracownikiem powiązane zdjęcie to możemy ustawić kaskadowe usuwanie za pomocą **WillCascadeOnDelete**

~~~ csharp

 modelBuilder.Entity<EmployeePhoto>()
                .HasKey(p=>p.EmployeeId)
                .HasRequired(p => p.PhotoOf)
                .WithOptional(p => p.Photo)
                .WillCascadeOnDelete(true);

~~~

### Ustawienie głównej encji

Przykład ustawienia zdjęcia jako encji nadrzędnej

~~~ csharp
 modelBuilder.Entity<EmployeePhoto>()
                .HasKey(p=>p.EmployeeId)
                .HasRequired(p => p.PhotoOf)
                .WithRequiredPrincipal(p => p.Photo)
                .WillCascadeOnDelete(true);


~~~
