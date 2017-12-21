# Entity Setup #

Entities represent the tables in the database and are the objects used when retrieving a record or records from the database.

Setup your Entity like this:
```
public class EntityName : Entity
{
    public EntityName()
    {
        Id = GuidComb.GenerateComb();
    }
    
    public Guid Id { get; set; }
    public string Property1 { get; set; }
    public int Property2 { get; set; }
    public int? Property3 { get; set; }
    public DateTime Property4 { get; set; }
    public bool Property5 { get; set; }
}
```
Whatever you replace EntityName with, is what the name of the table in the database will be.

These go in Domain > Model > Entities


Then map the Entity properties like this:
```
public class EntityNameMapping : EntityTypeConfiguration<EntityName>
{
    public EntityNameMapping()
    {
        HasKey(x => x.Id);

        Property(x => x.Id).IsRequired();
        Property(x => x.Property1).IsRequired();
        Property(x => x.Property2).IsRequired();
        Property(x => x.Property3).IsOptional();
        Property(x => x.Property4).IsRequired();
        Property(x => x.Property5).IsRequired();
    }
}
```
This is how you tell the database to handle the data types for the columns.

These go in Services > Data > Mapping


If you need to relate an Entity to some other Entity, you can do something like this:
```
public class EntityName : Entity
{
    public virtual AnotherEntity Property6 { get; set; }
    public virtual IList<SomeOtherEntity> Property7 { get; set; }
    public virtual IList<YetAnotherEntity> Property8 { get; get; }
}
```

And map it like this:
```
public class EntityNameMapping : EntityTypeConfiguration<EntityName>
{
    public EntityNameMapping()
    {
        HasOptional(x => x.Property6)
            .WithRequired(x => x.Property)
            .Map(x => x.MapKey("Property_Id"))
            .WillCascadeOnDelete(true);
        
        HasMany(x => x.Property7)
            .WithRequired(x => x.Property)
            .Map(x => x.MapKey("Property_Id"))
            .WillCascadeOnDelete(false);
        
        HasMany(t => t.Property8)
            .WithMany(t => t.Property)
            .Map(m =>
            {
                m.ToTable("EntitiesToEntitiesRelationship");
                m.MapLeftKey("LeftProperty_Id");
                m.MapRightKey("RightProperty_Id");
            });
    }
}
```

Finally, you just add the DbSet to the database context:
```
public class DatabaseContext : DbContext, IDatabaseContext
{
    ...
    
    public DbSet<EntityName> Table1 { get; set; }
    
    ...
}
```
This is in Service > Data > Context