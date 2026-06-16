# Certifikat


**I .NET genererer du et self-signed certifikat med denne kommando i terminalen:**
```
dotnet dev-certs https --export-path ./certificate.pfx --password "DinAdgangskode123!" --format pfx

```

**I din json skriver du:**
```
{
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://0.0.0.0:7123",
        "Certificate": {
          "Path": "certificate.pfx",
          "Password": "DinAdgangskode123!"
        }
      }
    }
  }
}
```

**Hvis du deployer til en Docker-container, skal din Dockerfile se sådan ud:**

```
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY . .
COPY certificate.pfx /app/certificate.pfx
ENV ASPNETCORE_URLS=https://+:7123
ENV ASPNETCORE_Kestrel__Certificates__Default__Path=/app/certificate.pfx
ENV ASPNETCORE_Kestrel__Certificates__Default__Password=DinAdgangskode123!
ENTRYPOINT ["dotnet", "SoftwareSecurityTest.dll"]
```


<img width="1440" height="1522" alt="image" src="https://github.com/user-attachments/assets/291966b9-4dfe-45d5-a715-ae97cd169839" />


Du kan eksportere certifikatet i både .pfx og .crt format. .crt er det offentlige certifikat uden privat nøgle, mens .pfx indeholder begge dele.
```
# PFX (indeholder privat nøgle + certifikat)
dotnet dev-certs https --export-path ./certificate.pfx --password "DinAdgangskode123!" --format pfx

# PEM (indeholder certifikat som .crt)
dotnet dev-certs https --export-path ./certificate.crt --format pem --no-password
```


I en Linux-container bruges typisk .crt + .key i stedet for .pfx:
```
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY . .
COPY certificate.crt /app/certificate.crt
COPY certificate.key /app/certificate.key
ENV ASPNETCORE_URLS=https://+:7123
ENV ASPNETCORE_Kestrel__Certificates__Default__Path=/app/certificate.crt
ENV ASPNETCORE_Kestrel__Certificates__Default__KeyPath=/app/certificate.key
ENTRYPOINT ["dotnet", "SoftwareSecurityTest.dll"]
```

Hvis du får beskeden:
```
A valid HTTPS certificate is already present.
```

Det betyder at Visual Studio allerede har oprettet og installeret et dev-certifikat — du behøver ikke oprette et nyt. Du skal bare eksportere det eksisterende:
```
bashdotnet dev-certs https --export-path ./certificate.pfx --password "DinAdgangskode123!
```


Her er det implenteret i din json:
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://0.0.0.0:7123",
        "Certificate": {
          "Path": "certificate.pfx",
          "Password": "DinAdgangskode123!"
        }
      }
    }
  }
}
```


Hvis du har behov for at starte på en frisk:
```dotnet dev-certs https --clean
dotnet dev-certs https --trust
dotnet dev-certs https --export-path ./certificate.pfx --password "DinAdgangskode123!" --format pfx

```
