```c#
public static string ConverterByteArrayParaStringBase64(byte[] imagem)
{
   return imagem != null ? "data:image/png;base64," + Convert.ToBase64String(imagem, 0, imagem.Length) : null;
}
```