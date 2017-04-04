# Relacja jeden-do-wielu

## Konwecja bez dodatkowych pól

Model
~~~ csharp
 public class Department
    {
        public int DepartmentID { get; set; }
        public string Name { get; set; }
        public ICollection<Employee> Employees { get; set; }
    }

 public class Employee
    {
        public int EmployeeID { get; set; }
        public string Name { get; set; }     
        public Department Department { get; set; }
    }
~~~

Na podstawie konwencji powstanie pole null o nazwie Department_DepartmentId 

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/6327b3c1-a583-4c0a-9f9a-55bdbaca3d9f/2017-04-04_1224.png)



## Konwecja z dodatkowym polem


Model

~~~ csharp

 public class Department
    {
        public int DepartmentID { get; set; }
        public string Name { get; set; }
        public ICollection<Employee> Employees { get; set; }
    }

 public class Employee
    {
        public int EmployeeID { get; set; }
        public string Name { get; set; }
        public int DepartmentId { get; set; }
        public Department Department { get; set; }
    }

~~~ 

Na podstawie konwencji powstanie kolumna not null o nazwie DepartmentId 

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/922b4bbd-3970-4221-8bbd-f01fa20e4038/2017-04-04_1215.png)


Jeśli chcemy, aby kolumna DepartmentId była not null to pole musi być typu Nullable:

~~~ csharp
 public int? DepartmentID { get;set;}
~~~ 


![](https://content.screencast.com/users/Sulmar/folders/Jing/media/4732b3e7-1e00-41f6-8c73-92c06acef1db/2017-04-04_1230.png)



## FluentAPI


Model

~~~ csharp

 public class Department
    {
        public int DepartmentID { get; set; }
        public string Name { get; set; }
        public ICollection<Employee> Employees { get; set; }
    }

 public class Employee
    {
        public int EmployeeID { get; set; }
        public string Name { get; set; }
        public Department Department { get; set; }
    }

~~~ 


Konfiguracja:

~~~ csharp
modelBuilder.Entity<Employee>()
                .HasRequired(e => e.Department)
                .WithMany(d => d.Employees);

~~~ 

Na podstawie konfiguracji powstanie pole not null o nazwie Department_DepartmentId 

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/eae0ef5a-a027-4f72-b683-909f6de84d2b/2017-04-04_1237.png)


Jeśli chcemy, aby kolumna Department_DepartmentId była null to możemy to zmienić za pomocą metody **HasOptional**.

~~~ csharp
 modelBuilder.Entity<Employee>()
                .HasOptional(e => e.Department)
                .WithMany(d => d.Employees);
~~~ 



![](https://content.screencast.com/users/Sulmar/folders/Jing/media/eae0ef5a-a027-4f72-b683-909f6de84d2b/2017-04-04_1237.png)


## Dodanie pola z kluczem obcym

Jeśli chcemy dodać pole klucza obcego to musimy w konfiguracji wskazać to pole za pomocą metody **HasForeignKey**

Model

~~~ csharp
public class Employee
    {
        public int EmployeeID { get; set; }
        public string Name { get; set; }

        public int? DepartmentId { get; set; }
        public Department Department { get; set; }
    }
~~~ 

Konfiguracja
~~~ csharp
 modelBuilder.Entity<Employee>()
                .HasOptional(e => e.Department)
                .WithMany(d => d.Employees)
                .HasForeignKey(e => e.DepartmentId);
~~~ 




![](https://content.screencast.com/users/Sulmar/folders/Jing/media/5d1932f1-8c00-4ec1-8c2b-0669c4b495ff/2017-04-04_1249.png)