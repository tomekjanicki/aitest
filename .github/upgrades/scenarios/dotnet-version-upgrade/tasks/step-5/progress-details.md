# progress-details for step-5

Wykonane działania:
- Dodano PackageReference do PocWebApplication.csproj dla:
  - Newtonsoft.Json 13.0.4
  - Antlr4.Runtime.Standard 4.9.3
  - jQuery 3.7.1
  - jQuery.Validation 1.21.0
  - Microsoft.jQuery.Unobtrusive.Validation 3.2.12

Wynik budowania po aktualizacjach:
- dotnet build nadal kończy się niepowodzeniem (21 błędów).
- Błędy wynikają głównie z braku System.Web i zduplikowanych atrybutów AssemblyInfo.

Wnioski i następne kroki:
1. Pliki wykorzystujące System.Web (BundleConfig, RouteConfig, FilterConfig, Global.asax.cs, kontrolery) muszą zostać zmigrowane do ASP.NET Core lub przeniesione do nowego projektu side-by-side. (step-6)
2. Należy usunąć/wygenerować ponownie AssemblyInfo lub wyłączyć generowanie AssemblyInfo w csproj, aby uniknąć duplikatów.
3. Kontynuować krok 6: migracja funkcji ASP.NET do ASP.NET Core.

