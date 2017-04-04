# Relacja jeden-do-wielu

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
        public int DepartmentID { get; set; }
        public Department Department { get; set; }
    }

~~~ 

Na podstawie konwencji powstanie kolumna 

![](https://content.screencast.com/users/Sulmar/folders/Jing/media/922b4bbd-3970-4221-8bbd-f01fa20e4038/2017-04-04_1215.png)