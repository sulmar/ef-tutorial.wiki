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


Dodanie zdjęcia do bazy danych

~~~ csharp 

var filename = @"marcin.jpg";

            var bytes = File.ReadAllBytes(filename);

           
            var employee = new Employee
            {
                Name = "Marcin",
                Photo = new EmployeePhoto
               {
                   Caption = "Zdjęcie",
                   Photo = bytes,
               },

           };

            using (var context = new MyContext())
            {
                context.Employees.Add(employee);

                context.SaveChanges();
            }

~~~




