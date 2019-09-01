```C#
public class BasicService
{
    protected readonly AppContexto _context;

    public BasicService(AppContexto context)
    {
        _context = context;
    }

    protected void SaveChangesApp()
    {
        _context.SaveChanges();
    }
}
```