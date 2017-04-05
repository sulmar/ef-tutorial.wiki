## FluentAPI

Dostosowanie kolumn

``` csharp
protected override void OnModelCreating(DbModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Artist>()
                .HasKey(p => p.ArtistId);
 
            modelBuilder.Entity<Artist>()
                .Property(p => p.FirstName)
                 .HasMaxLength(50);
 
            modelBuilder.Entity<Artist>()
                .Property(p => p.LastName)
                 .IsRequired();
 
             base.OnModelCreating(modelBuilder);
        }
```


Utworzenie klasy konfiguracyjnej

``` csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
    {
        public ArtistConfiguration()
        {
            HasKey(p => p.ArtistId);
 
            Property(p => p.FirstName)
                .HasMaxLength(50);
 
            Property(p => p.LastName)
                .IsRequired();
 
        }
    }

protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Configurations.Add(new ArtistConfiguration());
        base.OnModelCreating(modelBuilder);
    }

```

Dostowanie nazwy tabeli

``` csharp
class ArtistConfiguration : EntityTypeConfiguration<Artist>
    {
        public ArtistConfiguration()
        {
            ToTable("artists");
        }
    }
```


### Klucz podstawowy
~~~ csharp
            modelBuilder.Entity<Customer>()
                .HasKey(p => p.CustomerKey);
~~~


### Klucz zlozony

~~~ csharp
            modelBuilder.Entity<Customer>()
                .HasKey(p => new { p.CustomerKey, p.CompanyId });
~~~

## Ustawienie schematu bazy danych

``` csharp

protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.HasDefaultSchema("sales");
}

```


## Ustawienie schematu bazy danych dla tabeli

``` csharp

protected override void OnModelCreating(DbModelBuilder modelBuilder)
{
    modelBuilder.Entity<Customer>().ToTable("crm.Customers");
}

```

