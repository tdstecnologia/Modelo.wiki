```c#
Add-Migration create-schema-tds
 
Update-Database

IdentityDbContext<Usuario, Permissao, string>

DbContext

base.OnModelCreating(modelBuilder);
modelBuilder.HasDefaultSchema("tds");
```

```c#
public class AppContexto : IdentityDbContext<Usuario, Permissao, string>
{
    public AppContexto(DbContextOptions<AppContexto> opcoes) : base(opcoes)
    {
    }

    public DbSet<Curso> CursoDao { get; set; }
    public DbSet<Usuario> Usuarios { get; set; }
    public DbSet<Permissao> Permissoes { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.HasDefaultSchema("tds");
        modelBuilder.ApplyConfiguration(new CursoMapConfiguration());
        modelBuilder.ApplyConfiguration(new UsuarioMapConfiguration());
        modelBuilder.ApplyConfiguration(new PermissaoMapConfiguration());
    }

}
```