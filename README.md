# LIUConnect
## Your Professional Career Partner

## Configuration

The JWT signing key is **not** stored in the repository. Set it before running:

```bash
cd LIUConnect
dotnet user-secrets init
dotnet user-secrets set "JWT:Token" "<a long random string, at least 64 characters>"
```

Or set the environment variable `JWT__Token`.

