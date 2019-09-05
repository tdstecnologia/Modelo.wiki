```c#
public async Task<IdentityResult> Salvar(Usuario usuario, string senha)
{
    return await _userManager.CreateAsync(usuario, senha);
}

public async Task<IdentityResult> AdicionarPermissao(Usuario usuario, string permissao)
{
   return await _userManager.AddToRoleAsync(usuario, permissao);
}

public async Task Login(Usuario usuario, bool lembrar)
{
    await _signInManager.SignInAsync(usuario, lembrar);
}

public async Task<Usuario> PesquisarUsuarioPeloEmail(string email)
{
    return await _userManager.FindByEmailAsync(email);
}

public async Task Logout()
{
    await _signInManager.SignOutAsync();
}
```

```c#
public class PermissaoRepository : BasicRepository
{
    private readonly RoleManager<Permissao> _roleManager;

    public PermissaoRepository(AppContexto contexto, RoleManager<Permissao> roleManager) : base(contexto)
    {
        _roleManager = roleManager;
    }
}
```

```c#
public async Task<bool> ExistePermissao(string permissao)
{
    return await _roleManager.RoleExistsAsync(permissao);
}

public Task<IdentityResult> Salvar(Permissao permissao)
{
   return _roleManager.CreateAsync(permissao);
}

public List<Permissao> ListarTodos()
{
    return _context.Permissoes.ToList();
}

public Permissao PesquisarPorId(string id)
{
    return _context.Permissoes.Find(id);
}

public  void Atualizar(Permissao permissao)
{
   _context.Update(permissao);
}

public void Excluir(Permissao permissao)
{
    _roleManager.DeleteAsync(permissao);
}
```


```c#
public class PermissaoRepository : BasicRepository
{
    private readonly RoleManager<Permissao> _roleManager;

    public PermissaoRepository(AppContexto contexto, RoleManager<Permissao> roleManager) : base(contexto)
    {
        _roleManager = roleManager;
    }

    public async Task<bool> ExistePermissao(string permissao)
    {
        return await _roleManager.RoleExistsAsync(permissao);
    }

    public Task<IdentityResult> Salvar(Permissao permissao)
    {
       return _roleManager.CreateAsync(permissao);
    }

    public List<Permissao> ListarTodos()
    {
        return _context.Permissoes.ToList();
    }

    public Permissao PesquisarPorId(string id)
    {
        return _context.Permissoes.Find(id);
    }

    public  void Atualizar(Permissao permissao)
    {
       _context.Update(permissao);
    }

    public void Excluir(Permissao permissao)
    {
        _roleManager.DeleteAsync(permissao);
    }

}
```