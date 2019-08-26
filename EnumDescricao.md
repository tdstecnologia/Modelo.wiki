```c#
public class EnumDescricao : Attribute
{
    public string Value { get; private set; }

    public EnumDescricao(string value)
    {
        Value = value;
    }
}
```