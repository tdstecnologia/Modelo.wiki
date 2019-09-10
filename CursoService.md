```c#
public List<Curso> PesquisarPorNomeDescricao(string texto)
{
    List<Curso> cursos = _cursoRespository.PesquisarPorNomeDescricao(texto);

    return cursos;
}



public IPagedList<Curso> ListarComPaginacao(int? pagina)
{
    return _cursoRespository.ListarComPaginacao(pagina); ;
}

public class CursoService : BasicService
{
private readonly CursoRespository _cursoRespository;

public CursoService(AppContexto context) : base(context)
{
    _cursoRespository = new CursoRespository(context);
}

public List<Curso> ListarTodos()
{
    return _cursoRespository.ListarTodos();
}

public void Salvar(Curso curso)
{
    _context.Add(curso);
    SaveChangesApp();
}

public Curso PesquisarPorId(int? id)
{
    return _cursoRespository.PesquisarPorId(id);
}

public void Atualizar(Curso curso)
{
    _cursoRespository.Atualizar(curso);
    SaveChangesApp();
}

public void Excluir(int? id)
{
    var curso = PesquisarPorId(id);
    _cursoRespository.Excluir(curso);
    SaveChangesApp();
}

public List<Curso> PesquisarPorNomeDescricao(string texto)
{
    List<Curso> cursos = _cursoRespository.PesquisarPorNomeDescricao(texto);

    return cursos;
}
}
```

```c#
public class CursoService : BasicService
{
    private readonly CursoRespository _cursoRespository;

    public CursoService(AppContexto context) : base(context)
    {
        _cursoRespository = new CursoRespository(context);
    }

    public List<Curso> ListarTodos()
    {
        return _cursoRespository.ListarTodos();
    }

    public void Salvar(Curso curso)
    {
        _context.Add(curso);
        SaveChangesApp();
    }

    public Curso PesquisarPorId(int? id)
    {
        return _cursoRespository.PesquisarPorId(id);
    }

    public void Atualizar(Curso curso)
    {
        _cursoRespository.Atualizar(curso);
        SaveChangesApp();
    }

    public void Excluir(int? id)
    {
        var curso = PesquisarPorId(id);
        _cursoRespository.Excluir(curso);
        SaveChangesApp();
    }

    public List<Curso> PesquisarPorNomeDescricao(string texto)
    {
        List<Curso> cursos = _cursoRespository.PesquisarPorNomeDescricao(texto);

        return cursos;
    }
}
```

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