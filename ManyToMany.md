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

~~~ csharp
modelBuilder.Entity<Employee>()
                .HasMany(e => e.Projects)
                .WithMany(e => e.Employees);

~~~


![](https://content.screencast.com/users/Sulmar/folders/Jing/media/195370a0-01ff-4b1d-bd11-d329cb5ad813/2017-04-04_1320.png)