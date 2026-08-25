# step-5: Update NuGet packages

## Cel
Zaktualizować niekompatybilne pakiety NuGet do wersji kompatybilnych z net10.0 lub znaleźć zamienniki. Przenieść wpisy z packages.config do PackageReference tam, gdzie to możliwe.

## Scope Inventory

- Pakiety do rozważenia (z assessment.md):
  - Antlr (3.5.0.2) → rozważyć Antlr4.Runtime.Standard
  - jQuery (3.3.1) → zaktualizować do 3.7.1 lub użyć LibMan
  - jQuery.Validation (1.17.0) → 1.21.0
  - Microsoft.AspNet.Web.Optimization (1.1.3) → niekompatybilny z .NET Core (zastąpić)
  - Microsoft.jQuery.Unobtrusive.Validation → zaktualizować
  - Newtonsoft.Json (11.0.1) → 13.0.4

## Plan
1. Dodać PackageReference dla paczek, które mają wersje zgodne z net10.0 (wykonane: kilka wpisów dodano do csproj jako początek migracji).
2. Dla paczek klienckich rozważyć LibMan lub przeniesienie plików statycznych zamiast NuGet.
3. Zidentyfikować pakiety niekompatybilne i przygotować listę zamienników/rozwiązań (tasks/step-5.03).
4. Uruchomić `dotnet restore` i `dotnet build` w celu weryfikacji efektu.

**Done when**: PackageReference zaktualizowane lub udokumentowane; lista pakietów niekompatybilnych z rekomendacjami utworzona.
