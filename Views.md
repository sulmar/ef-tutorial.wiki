

### Generowanie widoków za pomocą Power Tools
https://msdn.microsoft.com/en-us/data/dn469601#powerTools

uwaga: po każdej zmianie modelu należy wygenerować widoki


Generowanie widoków z kodu
https://msdn.microsoft.com/en-us/data/dn469601.aspx#generating

### Automatyczne generowanie widoków

Instalacja biblioteki EFInteractiveViews

```
PM> Install-Package EFInteractiveViews
``` 

Użycie biblioteki

``` csharp
using (var ctx = new MyContext())
{
    InteractiveViews
        .SetViewCacheFactory(
            ctx, 
            new FileViewCacheFactory(@"C:\MyViews.xml"));
}

```

https://blog.3d-logic.com/2013/12/14/using-pre-generated-views-without-having-to-pre-generate-views-ef6/