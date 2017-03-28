## Standardowe Konwencje

 - Type Discovery
 - PrimaryKey Convention - właściwość ma w nazwie ID (wielkość liter nie znaczenia)
 - Relationship Convention
 - Complex Type Convention - tworzony jeśli klasa nie ma klucza
 - Connection String Convention

## Usuwanie konwencji

``` csharp
protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Conventions.Remove<PluralizingTableNameConvention>();
}

``` 
