## Implementacja interfejsu IDatabaseInitializer

~~~ csharp 

   public class MyInitializer : IDatabaseInitializer<MyContext>
    {
        public void InitializeDatabase(MyContext context)
        {
            if (!context.Database.Exists() || !context.Database.CompatibleWithModel(true))
            {
                context.Database.Delete();
                context.Database.Create();
            }
            //context.Database.ExecuteSqlCommand("Custom SQL Command here");
        }
    }

~~~

### Rejestracja własnego inicjalizatora

~~~
 public class MyContext :DbContext
     {
         public MyContext() : base("MyDatabase")
         {
             Database.SetInitializer(new MyInitializer());
         } 
     }
~~~


## Użycie wbudowanego inicjalizatora 

Można zmodyfikować działanie wbudowanego inicjalizatora:

~~~ csharp

 public class EFInitialise : DropCreateDatabaseIfModelChanges<EFContext>
      {
      }

~~~

