
## Typ geograficzny

Dodaj referencje System.Data.Entity


``` csharp

public class Customer
    {
        public int CustomerId { get; set; }
 
        public string City { get; set; }
 
        public DbGeography Location { get; set; }
    }


private static void AddCustomersTest()
        {
            var customers = new List<Customer>
            {
                new Customer
                {
                     City = "Warszawa",
                     Location = DbGeography.FromText("POINT(52.13 21.0)"),
                },
 
                new Customer
                {
                     City = "Gdansk",
                     Location = DbGeography.FromText("POINT(54.22 18.40)"),
                },
 
                 new Customer
                {
                     City = "Poznań",
                     Location = DbGeography.FromText("POINT(52.25 16.55)"),
                },
 
 
                new Customer
                {
                     City = "Bydgoszcz",
                     Location = DbGeography.FromText("POINT(53.10 18.00)"),
                },
             };
 
            using (var context = new CustomersContext())
            {
                context.Customers.AddRange(customers);
 
                context.SaveChanges();
            }
        }




``` 

## Wyszukiwanie najbliższego punktu

``` csharp

private static void FindClosestCustomerTest()
        {
            var myLocation = DbGeography.FromText("POINT(54.35 18.33)");
 
            using (var context = new CustomersContext())
            {
 
                var customer = (from u in context.Customers
                                orderby u.Location.Distance(myLocation)
                                select u).FirstOrDefault();
 
                Console.WriteLine($"The closest customer to you is: {customer.City}.");
 
            }
        }
```
