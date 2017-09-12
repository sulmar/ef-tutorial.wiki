## Uruchomienie zapytania SQL (fire and forgot) 

``` csharp
context
  .Database
  .ExecuteSqlCommand($"UPDATE Users SET FirstName = {value} WHERE Id = {id}");
```



### Pobranie danych


~~~ csharp
context
  .Database
  .FromSql<User>($"SELECT * FROM Users WHERE LastName like {lastname}");

~~~

