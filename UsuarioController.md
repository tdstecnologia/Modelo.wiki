```c#
public async Task<IActionResult> Logout()
{
    await _usuarioService.Logout();
    return RedirectToAction("Index", "Home");
}

[HttpGet]
public IActionResult Cadastro()
{
    return View("Cadastro");
}

[HttpPost]
public async Task<IActionResult> Cadastro(CadastroUsuarioViewModel model)
{
    if (ModelState.IsValid)
    {
        Usuario usuario = model.ConverterParaUsuario();

        IdentityResult result = await _usuarioService.Salvar(usuario, model.Senha);

        if (result.Succeeded)
        {
            await _usuarioService.AdicionarPermissao(usuario, "Administrador");
            await _usuarioService.Login(usuario, false);
            return RedirectToAction("Index", "Home");
        }
        else
        {
            foreach (var erro in result.Errors)
                ModelState.AddModelError("", erro.Description.ToString());
            return View("Cadastro");
        }
    }
    else
    {
        return View("Cadastro");
    }
}

[AllowAnonymous]
[HttpGet]
public async Task<IActionResult> Login()
{
    if (User.Identity.IsAuthenticated)
    {
        await _usuarioService.Logout();
    }

    return View();
}

[AllowAnonymous]
[HttpPost]
public async Task<IActionResult> Login(LoginViewModel model)
{
    if (ModelState.IsValid)
    {
        var usuario = await _usuarioService.PesquisarUsuarioPeloEmail(model.Email);

        if (usuario != null)
        {

            if (SecurityUtil.CompararSenhas(usuario, model.Senha))
            {
                await _usuarioService.Login(usuario, false);

                return RedirectToAction("Index", "Home");
            }
            else
            {
                ModelState.AddModelError("", "Senha inválida");
            }
        }
        else
        {
            ModelState.AddModelError("", "Email inválido");
        }
    }
    return View(model);
}
```

```c#
public class UsuarioController : Controller
{

    private readonly UsuarioService _usuarioService;
    public UsuarioController(UsuarioService usuarioService)
    {
        _usuarioService = usuarioService;
    }
}
```

```c#
public class UsuarioController : Controller
{

    private readonly UsuarioService _usuarioService;
    public UsuarioController(UsuarioService usuarioService)
    {
        _usuarioService = usuarioService;
    }

    public async Task<IActionResult> Logout()
    {
        await _usuarioService.Logout();
        return RedirectToAction("Index", "Home");
    }

    [HttpGet]
    public IActionResult Cadastro()
    {
        return View("Cadastro");
    }

    [HttpPost]
    public async Task<IActionResult> Cadastro(CadastroUsuarioViewModel model)
    {
        if (ModelState.IsValid)
        {
            Usuario usuario = model.ConverterParaUsuario();

            IdentityResult result = await _usuarioService.Salvar(usuario, model.Senha);

            if (result.Succeeded)
            {
                await _usuarioService.AdicionarPermissao(usuario, "Administrador");
                await _usuarioService.Login(usuario, false);
                return RedirectToAction("Index", "Home");
            }
            else
            {
                foreach (var erro in result.Errors)
                    ModelState.AddModelError("", erro.Description.ToString());
                return View("Cadastro");
            }
        }
        else
        {
            return View("Cadastro");
        }
    }

    [AllowAnonymous]
    [HttpGet]
    public async Task<IActionResult> Login()
    {
        if (User.Identity.IsAuthenticated)
        {
            await _usuarioService.Logout();
        }

        return View();
    }

    [AllowAnonymous]
    [HttpPost]
    public async Task<IActionResult> Login(LoginViewModel model)
    {
        if (ModelState.IsValid)
        {
            var usuario = await _usuarioService.PesquisarUsuarioPeloEmail(model.Email);

            if (usuario != null)
            {

                if (SecurityUtil.CompararSenhas(usuario, model.Senha))
                {
                    await _usuarioService.Login(usuario, false);

                    return RedirectToAction("Index", "Home");
                }
                else
                {
                    ModelState.AddModelError("", "Senha inválida");
                }
            }
            else
            {
                ModelState.AddModelError("", "Email inválido");
            }
        }
        return View(model);
    }
}
```

```c#
public async Task<IActionResult> Logout()
{
    await _usuarioService.Logout();
    return RedirectToAction("Index", "Home");
}

[HttpGet]
public IActionResult Cadastro()
{
    return View("Cadastro");
}

[HttpPost]
public async Task<IActionResult> Cadastro(CadastroUsuarioViewModel model)
{
    if (ModelState.IsValid)
    {
        Usuario usuario = model.ConverterParaUsuario();

        IdentityResult result = await _usuarioService.Salvar(usuario, model.Senha);

        if (result.Succeeded)
        {
            await _usuarioService.AdicionarPermissao(usuario, "Administrador");
            await _usuarioService.Login(usuario, false);
            return RedirectToAction("Index", "Home");
        }
        else
        {
            foreach (var erro in result.Errors)
                ModelState.AddModelError("", erro.Description.ToString());
            return View("Cadastro");
        }
    }
    else
    {
        return View("Cadastro");
    }
}

[AllowAnonymous]
[HttpGet]
public async Task<IActionResult> Login()
{
    if (User.Identity.IsAuthenticated)
    {
        await _usuarioService.Logout();
    }

    return View();
}

[AllowAnonymous]
[HttpPost]
public async Task<IActionResult> Login(LoginViewModel model)
{
    if (ModelState.IsValid)
    {
        var usuario = await _usuarioService.PesquisarUsuarioPeloEmail(model.Email);

        if (usuario != null)
        {

            if (SecurityUtil.CompararSenhas(usuario, model.Senha))
            {
                await _usuarioService.Login(usuario, false);

                return RedirectToAction("Index", "Home");
            }
            else
            {
                ModelState.AddModelError("", "Senha inválida");
            }
        }
        else
        {
            ModelState.AddModelError("", "Email inválido");
        }
    }
    return View(model);
}
```