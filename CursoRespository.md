```c#
public IPagedList<Curso> ListarComPaginacao(int? pagina)
{
    return _cursoRespository.ListarComPaginacao(pagina); ;
}


public IPagedList<Curso> ListarComPaginacao(int? pagina)
{
    int numeroPagina = (pagina ?? 1);
    IPagedList<Curso> cursosPaginacao = _context.CursoDao.ToPagedList( numeroPagina, Parametros.ITENS_POR_PAGINA);
    return cursosPaginacao;
}


public CursoRespository(AppContexto context) : base(context)
{
}

public List<Curso> ListarTodos()
{
    return  _context.CursoDao.ToList();
}

public void Salvar(Curso curso)
{
    _context.Add(curso);
}

public Curso PesquisarPorId(int? id)
{
    return _context.CursoDao.Find(id);
}

public List<Curso> PesquisarPorNomeDescricao(string texto)
{
    List<Curso> cursos = _context.CursoDao.Where(x => EF.Functions.ILike(x.Nome, $"%{texto}%") || EF.Functions.ILike(x.Descricao, $"%{texto}%")).OrderBy(x => x.Nome).ToList();

    return cursos;
}

public void Atualizar(Curso curso)
{
    _context.Update(curso);
    _context.Entry<Curso>(curso).Property(c => c.Banner).IsModified = false;
}

public void Excluir(Curso curso)
{
    _context.CursoDao.Remove(curso);
}
```


```c#
cursos.ForEach(c =>
{
    if (c.Banner != null)
    {
        c.BannerBase64 = "data:image/png;base64," + Convert.ToBase64String(c.Banner, 0, c.Banner.Length);
    }
});

public class CursoRespository : BasicRepository
{
    public CursoRespository(AppContexto context) : base(context)
    {
    }
}

public class CursoRespository : BasicRepository
{
    public CursoRespository(AppContexto context) : base(context)
    {
    }

    public async Task<List<Curso>> ListarTodos()
    {
        List<Curso> cursos = await _context.CursoDao.ToListAsync();

        cursos.ForEach(c =>
        {
            if (c.Banner != null)
            {
                //c.BannerBase64 = "data:image/png;base64," + Convert.ToBase64String(c.Banner, 0, c.Banner.Length);
            }
        });

        return cursos;
    }
}


public async Task<List<Curso>> ListarTodos()
{
    List<Curso> cursos = await _context.CursoDao.ToListAsync();

    cursos.ForEach(c =>
    {
        if (c.Banner != null)
        {
            c.BannerBase64 = "data:image/png;base64," + Convert.ToBase64String(c.Banner, 0, c.Banner.Length);
        }
    });

    return cursos;
}
```