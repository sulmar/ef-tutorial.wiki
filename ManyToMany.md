# Relacja wiele-do-wielu

## Konwencja

Model

~~~ csharp

 public class Employee
    {
        public int EmployeeId { get; set; }
        public string Name { get; set; }
        public ICollection<Project> Projects { get; set; }
    }

public class Project
    {
        public int ProjectId { get; set; }
        public string Name { get; set; }
        public virtual ICollection<Employee> Employees { get; set; }
    }
~~~

EF automatycznie utworzy tabelę pośredniczącą wraz kluczami obcymi:

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/d0aa999f-b382-4a68-9f72-093aba504679/2017-04-04_1315.png)


## Fluent API

To samo można otrzymać za pomocą konfiguracji:

~~~ csharp
   modelBuilder.Entity<Project>()
                .HasMany(e => e.Employees)
                .WithMany(e => e.Projects);

~~~

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/749920bc-b5d7-42cc-882d-adafb27745fb/2017-04-04_1323.png)

Jeśli zamienimy miejscami pola otrzymamy inną nazwę tabeli

~~~ csharp
modelBuilder.Entity<Employee>()
                .HasMany(e => e.Projects)
                .WithMany(e => e.Employees);

~~~


![](https://content.screencast.com/users/Sulmar/folders/Jing/media/195370a0-01ff-4b1d-bd11-d329cb5ad813/2017-04-04_1320.png)


### Zmiana nazwy tabeli pośredniczącej

~~~ csharp
modelBuilder.Entity<Employee>()
                .HasMany(e => e.Projects)
                .WithMany(e => e.Employees)
                .Map(m=>
                {
                    m.ToTable("EmployeesInProject");
                    m.MapLeftKey("EmployeeId");
                    m.MapRightKey("ProjectId");
                });

~~~

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/52276acd-e715-4a6b-9b61-c705436f9a44/2017-04-04_1328.png)