```c#
public class CursoService : BasicService
{
    private readonly CursoRespository _cursoRespository;

    public CursoService(AppContexto context) : base(context)
    {
        _cursoRespository = new CursoRespository(context);
    }
}
```