# step-6: Migrate ASP.NET features to ASP.NET Core (side-by-side)

## Cel
Utworzyć nowy projekt ASP.NET Core obok istniejącego projektu i przenieść kontrolery, widoki i zasoby statyczne, zastępując Global.asax, RouteConfig, FilterConfig oraz System.Web.Optimization odpowiednikami w ASP.NET Core.

## Plan działań
1. Utworzyć nowy projekt: dotnet new mvc -n PocWebApplication.Core
2. Dodać nowy projekt do solution: dotnet sln add
3. Skopiować kontrolery i widoki z istniejącego projektu do nowego projektu (dostosować namespace/using jeśli potrzeba)
4. Przekształcić Global.asax inicjalizację do Program.cs/Startup (middleware)
5. Zastąpić bundling (System.Web.Optimization) przez statyczne pliki lub narzędzia front-endowe
6. Zbudować i uruchomić nowy projekt; poprawić błędy

**Done when**: Nowy projekt zbuduje się pomyślnie i podstawowe kontrolery/widoki działają lokalnie.

## Źródła
- assessment.md
- tasks/step-4/progress-details.md
