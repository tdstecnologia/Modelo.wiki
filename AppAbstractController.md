```c#
public class HomeController : AppAbstractController

AddMensagemSucesso("Curso Cadastrado");

public class AppAbstractController : Controller
{
    public void AddMensagemAlerta(string msg)
    {
        TempData["_AppMensagemAlerta"] = msg;
    }
    public void AddMensagemErro(string msg)
    {
        TempData["_AppMensagemErro"] = msg;
    }

    public void AddMensagemSucesso(string msg)
    {
        TempData["_AppMensagemSucesso"] = msg;
    }
}
```