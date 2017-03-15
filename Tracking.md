
## Stany encji

 * **Detached** Odłączona

 * **Added** Dodana

 * **Changed** Zmodyfikowana

 * **Deleted** Usunięta

 * **Unchaged** Niezmieniona

## Sprawdzenie stanu encji

~~~ csharp
var state = context.Entry(customer).State
~~~

## Zmiana stanu encji
~~~ csharp
context.Entry(customer).State = EntityState.Changed;
~~~

## Pobranie encji z **Entity State Manager**
~~~ csharp
var entities = context.ChangeTracker.Entries();
~~~

