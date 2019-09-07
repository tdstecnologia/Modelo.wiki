```c#
services.AddIdentity<Usuario, Permissao>()
                            .AddDefaultUI(UIFramework.Bootstrap4)
                            .AddEntityFrameworkStores<AppContexto>();
```

```c#
services.AddScoped<PermissaoService, PermissaoService>();
```

```c#
services.AddScoped<PermissaoService, PermissaoService>();

app.UseAuthentication();

public IConfiguration Configuration { get; }

public Startup(IConfiguration configuration)
{
    Configuration = configuration;
}

public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
}

public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    ...
    app.UseMvcWithDefaultRoute();
}
```