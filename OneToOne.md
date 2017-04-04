# Relacja Jeden-do-jeden

## Podstawowy model

~~~ csharp 

public class Employee
    {
        public int EmployeeId { get; set; }
        public string Name { get; set; }
        public Address Address { get; set; }
    }

 public class Address
    {
        public int AddressId { get; set; }
        public string Street { get; set; }
        public string City { get; set; }

        public Employee Employee { get; set; }
    }
~~~

## Domyślna konwencja

Trudno jest określić, która encja jest zależna od której więc nie jest możliwe utworzenie domyślnej konwencji.
Trzeba użyć konfiguracji.


