```c#
public class CursoMapConfiguration : IEntityTypeConfiguration<Curso>
{
    public void Configure(EntityTypeBuilder<Curso> builder)
    {
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Nome)
            .IsRequired()
            .HasMaxLength(100)
            .HasColumnType("varchar")
            .HasColumnName("nome");

        builder.Property(x => x.Turno)
           .HasConversion(DominioConverter.ConverterDomTurno());

        builder.ToTable("tb01_curso");
    }
}
```