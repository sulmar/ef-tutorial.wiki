# Indeksy

## Utworzenie pojedynczego indeksu na pojedynczej kolumnie
~~~ csharp
modelBuilder.Entity<MyEntity>()
    .Property(e => e.MyProperty)
    .HasColumnAnnotation(
        IndexAnnotation.AnnotationName, 
        new IndexAnnotation(new IndexAttribute()));

~~~

## Utworzenie wielu indeksów na pojedynczej kolumnie

~~~ csharp 

modelBuilder.Entity<MyEntity>()
    .Property(e => e.MyProperty)
    .HasColumnAnnotation(
        IndexAnnotation.AnnotationName, 
        new IndexAnnotation(new[]
            {
                new IndexAttribute("Index1"),
                new IndexAttribute("Index2") { IsUnique = true }
            }));
~~~ 


## Utworzenie indeksu wielokolumnowego

~~~ csharp

modelBuilder.Entity<MyEntity>()
    .Property(e => e.MyProperty1)
    .HasColumnAnnotation(
        IndexAnnotation.AnnotationName,
        new IndexAnnotation(new IndexAttribute("MyIndex", 1)));

modelBuilder.Entity<MyEntity>()
    .Property(e => e.MyProperty2)
    .HasColumnAnnotation(
        IndexAnnotation.AnnotationName, 
        new IndexAnnotation(new IndexAttribute("MyIndex", 2)));

~~~ 

### Zastosowanie rozszerzenia

Instalacja
~~~
> Install-Package EntityFramework.IndexingExtensions
~~~

Użycie

~~~ csharp
 modelBuilder.Entity<Customer>()
        .HasIndex("IX_Customers_Name",          // Provide the index name.
            e => e.Property(x => x.LastName),   // Specify at least one column.
            e => e.Property(x => x.FirstName))  // Multiple columns as desired.

        .HasIndex("IX_Customers_EmailAddress",  // Supports fluent chaining for more indexes.
            IndexOptions.Unique,                // Supports flags for unique and clustered.
            e => e.Property(x => x.EmailAddress)); 

~~~

na podst. [How to create index in Entity Framework 6.2 with code first](http://stackoverflow.com/questions/22618237/how-to-create-index-in-entity-framework-6-2-with-code-first)
