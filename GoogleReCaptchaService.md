```c#
public class GoogleReCaptchaService
{
    public static bool IsReCaptchaValido(string recaptcha)
    {
        try
        {
            WebClient webcClient = new WebClient();
            string secretKey = ConfiguracaoAmbiente.GoogleReCaptcha.SecretKey;
            var jsonResult = webcClient.DownloadString(string.Format("https://www.google.com/recaptcha/api/siteverify?secret={0}&response={1}", secretKey, recaptcha));
            var obj = JObject.Parse(jsonResult);
            return (bool)obj.SelectToken("success");
        }
        catch (Exception e)
        {
            e.ToString();
            return false;
        }
    }
}
```