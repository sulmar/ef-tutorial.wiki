## Tworzenie własnych konwencji

Przykład konwencji, która sprawdza nazwę właściwości

``` csharp
public class KeyConvention : Convention
    {
        public KeyConvention()
        {
            this.Properties<int>()
                 .Where(p => p.Name.EndsWith("Key"))
                 .Configure(p => p.IsKey());
        }
    }

``` 