```c#
_logger.LogInformation("ARQUIVO Construtor: " + Configuration.GetValue<string>("Arquivo"));

_logger.LogInformation("AMBIENTE: " + env.EnvironmentName);

private readonly ILogger<HomeController> _logger;

public HomeController(CursoService cursoService, ILogger<HomeController> logger)
{
    _cursoService = cursoService;
    _logger = logger; ;
}

_logger.LogInformation("Listagem de cursos...");





public IActionResult PesquisarCurso(CursoViewModel pesquisa)
{
    if (pesquisa.Texto != null && !String.IsNullOrEmpty(pesquisa.Texto))
    {
        List<Curso> cursos = _cursoService.PesquisarPorNomeDescricao(pesquisa.Texto);
        var viewModel = new CursoViewModel
        {
            Cursos = cursos
        };
        return View("Index", viewModel);
    }
    else
    {
        return RedirectToAction(nameof(Index));
    }
}
```




```c#
public IActionResult Index(int? pagina)
{
    IPagedList<Curso> cursos = _cursoService.ListarComPaginacao(pagina);
    var viewModel = new CursoViewModel
    {
        CursosComPaginacao = cursos
    };
    return View(viewModel);
}

int? pagina

public IActionResult Index(int? pagina)
{
IPagedList<Curso> cursos = _cursoService.ListarComPaginacao(pagina);
var viewModel = new CursoViewModel
{
    CursosComPaginacao = cursos
};
return View(viewModel);
}
```





```c#

List<Curso> cursos = await _cursoRespository.ListarTodos();

return View(cursos);

public HomeController(AppContexto context, CursoRespository cursoRespository)
{
    _context = context;
    _cursoRespository = cursoRespository;
}

private readonly CursoRespository _cursoRespository;

public async Task<IActionResult> Index()
{
    List<Curso> cursos = await _context.CursoDao.ToListAsync();

    cursos.ForEach(c =>
    {
        if (c.Banner != null)
        {
            c.BannerBase64 = "data:image/png;base64," + Convert.ToBase64String(c.Banner, 0, c.Banner.Length);
        }
    });

    return View(cursos);
}

List<Curso> cursos = await _context.CursoDao.ToListAsync();

cursos.ForEach(c =>
{
    if (c.Banner != null)
    {
        c.BannerBase64 = "data:image/png;base64," + Convert.ToBase64String(c.Banner, 0, c.Banner.Length);
    }
});

return View(cursos);


public string BannerBase64 { get; set; }

if (arquivo != null && arquivo.ContentType.ToLower().StartsWith("image/"))
{
    MemoryStream ms = new MemoryStream();
    await arquivo.OpenReadStream().CopyToAsync(ms);
    curso.Banner = ms.ToArray();
}
```

```c#
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Novo([Bind("Id,Nome,Descricao,QuantidadeAula,DataInicio,Turno,Banner")] Curso curso, IFormFile arquivo)
{
    if (ModelState.IsValid)
    {
        if (arquivo == null || arquivo.ContentType.ToLower().StartsWith("image/"))
        {
            MemoryStream ms = new MemoryStream();
            await arquivo.OpenReadStream().CopyToAsync(ms);
            curso.Banner = ms.ToArray();

            _context.Add(curso);
            await _context.SaveChangesAsync();
            return RedirectToAction(nameof(Index));
        }
    }
    return View(curso);
}
```

```c#
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

```c#
private readonly AppContexto _context;

public HomeController(AppContexto context)
{
    _context = context;
}

[HttpGet]
public IActionResult Novo()
{
  return View();
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Novo([Bind("Id,Nome,Descricao,QuantidadeAula,DataInicio")] Curso curso)
{
    if (ModelState.IsValid)
    {
        _context.Add(curso);
        await _context.SaveChangesAsync();
        return RedirectToAction(nameof(Index));
    }
    return View(curso);
}

public async Task<IActionResult> Detalhes(int? id)
{
    if (id == null)
    {
        return NotFound();
    }

    var curso = await _context.CursoDao.FirstOrDefaultAsync(m => m.Id == id);
    if (curso == null)
    {
        return NotFound();
    }

    return View(curso);
}

public async Task<IActionResult> Alterar(int? id)
{
    if (id == null)
    {
        return NotFound();
    }

    var curso = await _context.CursoDao.FindAsync(id);

    if (curso == null)
    {
        return NotFound();
    }
    return View(curso);
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Alterar(int id, [Bind("Id,Nome,Descricao,QuantidadeAula,DataInicio")] Curso curso)
{
    if (id != curso.Id)
    {
        return NotFound();
    }

    if (ModelState.IsValid)
    {
        _context.Update(curso);
        await _context.SaveChangesAsync();


        return RedirectToAction(nameof(Index));
    }
    return View(curso);
}

public async Task<IActionResult> Excluir(int? id)
{
    if (id == null)
    {
        return NotFound();
    }

    var curso = await _context.CursoDao
        .FirstOrDefaultAsync(m => m.Id == id);
    if (curso == null)
    {
        return NotFound();
    }

    return View(curso);
}

[HttpPost, ActionName("Excluir")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> ConfirmarExclusao(int id)
{
    var curso = await _context.CursoDao.FindAsync(id);
    _context.CursoDao.Remove(curso);
    await _context.SaveChangesAsync();
    return RedirectToAction(nameof(Index));
}
```