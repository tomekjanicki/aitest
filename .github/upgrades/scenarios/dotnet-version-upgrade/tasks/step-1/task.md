# step-1: Inventory assessment

## Cel
Przejrzeć assessment.md i zidentyfikować wszystkie projekty, pliki i pakiety wymienione jako niekompatybilne z net10.0; sporządzić listę elementów wymagających uwagi przed konwersją.

## Scope Inventory

- Projekty dotknięte:
  - PocWebApplication\PocWebApplication.csproj (net48)

- Kluczowe niekompatybilności (z assessment.md):
  - SDK-style: projekt nie jest SDK-style (wymaga konwersji)
  - TFM: obecny TargetFramework = net48, proponowany = net10.0
  - Pakiety NuGet wymagające uwagi:
	- Antlr (3.5.0.2) — zalecana zamiana na Antlr4 (4.6.6 lub nowszy)
	- jQuery (3.3.1) — ma lukę; zaktualizować do 3.7.1
	- jQuery.Validation (1.17.0) — zaktualizować do 1.21.0
	- Microsoft.AspNet.Web.Optimization (1.1.3) — niezgodny z .NET Core; zastąpić
	- Microsoft.jQuery.Unobtrusive.Validation — przestarzały; zaktualizować
	- Newtonsoft.Json (11.0.1) — zaktualizować do 13.0.4
  - Binding redirects: 4 problemy (konflikty manualnych redirectów; wymagane poprawki dla Newtonsoft.Json, WebGrease, Microsoft.CodeDom.Providers.DotNetCompilerPlatform)
  - API niekompatybilne (wybrane): System.Web.Optimization.Bundle*, System.Web.Mvc.ActionResult/ViewResult, RouteCollection, GlobalFilterCollection, HttpApplication

- Affected files (przykłady; sprawdzić pełną listę w assessment.md):
  - Global.asax, Global.asax.cs
  - App_Start/RouteConfig.cs
  - App_Start/FilterConfig.cs
  - Views/* (widoki korzystające z System.Web)
  - packages.config (jeśli istnieje)
  - Web.config

## Key concerns
- ASP.NET (System.Web) wymaga najwięcej pracy — migracja do ASP.NET Core będzie wymagać przebudowy inicjalizacji aplikacji, routingu i filtrów oraz rozwiązania bundlingu.
- Niektóre pakiety NuGet są binarnie niekompatybilne lub zawierają luki bezpieczeństwa; wymagają aktualizacji lub zamienników.
- Binding redirects w Web.config konfliktują z automatycznymi redirectami — wymagają ręcznego przejrzenia.

## Next actions
1. Potwierdzić strategię migracji (side-by-side vs in-place) — step-2.
2. Przygotować gałąź/checkpoint Git — step-3.
3. Przystąpić do konwersji csproj do SDK-style — step-4.

## Źródło
Pełne szczegóły i pełna lista problemów: .github/upgrades/scenarios/dotnet-version-upgrade/assessment.md
