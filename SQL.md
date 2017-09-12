## Uruchomienie zapytania SQL (fire and forgot) 

``` csharp
context
  .Database
  .ExecuteSqlCommand($"UPDATE Users SET FirstName = {value} WHERE Id = {id}");
```
