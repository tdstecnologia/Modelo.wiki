```c#
public class SecurityUtil
    {
        public static bool CompararSenhas(Usuario usuario, string senha)
        {
            if (String.IsNullOrEmpty(senha))
            {
                return false;
            }

            if (usuario == null || String.IsNullOrEmpty(usuario.PasswordHash))
            {
                return false;
            }

            PasswordHasher<Usuario> passwordHasher = new PasswordHasher<Usuario>();
            return (passwordHasher.VerifyHashedPassword(usuario, usuario.PasswordHash, senha) != PasswordVerificationResult.Failed);
        }

    }
```