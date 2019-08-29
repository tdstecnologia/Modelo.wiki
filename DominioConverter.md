```c#
public static ValueConverter<DomTurno, string> ConverterDomTurno()
{
    ValueConverter<DomTurno, string> converter = new ValueConverter<DomTurno, string>(
    v => v.ToString(),
    v => (DomTurno)Enum.Parse(typeof(DomTurno), v));
    return converter;
}

.HasConversion(DominioConverter.ConverterDomTurno());
```