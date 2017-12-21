# Service Setup #

Services are are how Entities are added to and retrieved or deleted from the database.

Setup your Service Interface with the methods that you need:
```
public interface IServiceName
{
    EntityName Get(Guid id);
    IEnumerable<EntityName> Get();
    PagedList<EntityName> Get(int pageIndex, int pageSize);
    EntityName Add(EntityName entity);
    IEnumerable<EntityName> Add(IList<EntityName> entities);
    void Delete(EntityName entity);
    void Delete(IList<EntityName> entities);
}
```
These go in Domain > Interfaces > Services

Then implement the Interface like this:
```
public class ServiceName : IServiceName
{
    private readonly DatabaseContext _context;

    public ServiceName(IDatabaseContext context)
    {
        _context = context as DatabaseContext;
    }

    public EntityName Get(Guid id)
    {
        return _context.EntityName.FirstOrDefault(x => x.Id == id);
    }

    public IEnumerable<EntityName> Get()
    {
        return _context.EntityName.ToList();
    }

    public PagedList<EntityName> Get(int pageIndex, int pageSize)
    {
        var totalCount = _context.EntityName.Count();
        var results = _context.EntityName.Skip((pageIndex - 1) * pageSize).Take(pageSize).ToList();

        return new PagedList<EntityName>(results, pageIndex, pageSize, totalCount);
    }

    public EntityName Add(EntityName entity)
    {
        return _context.EntityName.Add(entity);
    }

    public IEnumerable<EntityName> Add(IList<EntityName> entities)
    {
        return _context.EntityName.AddRange(entities);
    }

    public void Delete(EntityName entity)
    {
        _context.EntityName.Remove(entity);
    }

    public void Delete(IList<EntityName> entities)
    {
        _context.EntityName.RemoveRange(entities);
    }
}
```
These go in Services

Finally, add the Service to the IOC container:
```
public static partial class UnityHelper
{
    private static IUnityContainer BuildUnityContainer(UnityContainer container)
    {
        ...
        
        container.BindInRequestScope<IServiceName, ServiceName>();

        ...
    }
}
```
This is in IOC