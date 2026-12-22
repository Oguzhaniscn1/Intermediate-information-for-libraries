# FluentValidation Çalışması

FluentValidation kütüphanesini hem MVC formlarında hem de Web API'de denediğim proje.

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Entity Framework](https://img.shields.io/badge/Entity%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

## Özellikler

- Müşteri ve iç içe adres doğrulaması
- Özel hata mesajları ve yaş kuralı
- Aynı validator'ı MVC ve API tarafında kullanma

## Kurulum

```bash
git clone https://github.com/Oguzhaniscn1/Intermediate-information-for-libraries.git
cd "Intermediate-information-for-libraries"
cd FluentValidationApp.Web
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:ConStr" "KENDI_SQL_SERVER_BAGLANTIN"
dotnet ef database update
dotnet run
```
