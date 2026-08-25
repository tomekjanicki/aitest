# progress-details for step-6

Wykonane działania:

- Utworzono projekt side-by-side: PocWebApplication.Core (ASP.NET Core MVC)
- Dodano projekt do rozwiązania
- Sklonowano kontrolery, widoki i zasoby statyczne do nowego projektu
- Zmieniono HomeController na ASP.NET Core (using Microsoft.AspNetCore.Mvc; IActionResult)
- Zaktualizowano _Layout.cshtml: zastąpiono @Styles.Render/@Scripts.Render oraz Html.ActionLink na odpowiedniki ASP.NET Core
- Zbudowano projekt PocWebApplication.Core pomyślnie (dotnet build zakończony sukcesem)

Wynik budowania:
- PocWebApplication.Core zbudował się poprawnie; podstawowe widoki i kontrolery skopiowane i dostosowane.

Następne kroki:
1. Dopracować routing i middleware (przenieść konfigurację z Global.asax/RouteConfig/FilterConfig do Program.cs/Startup projektu Core)
2. Przenieść logikę inicjalizacji aplikacji i konfigurację usług (DI, logowanie)
3. Przeprowadzić testy manualne i integracyjne

Pliki zmodyfikowane/utworzone:
- PocWebApplication.Core/ (nowy projekt)
- tasks/step-6/task.md
- tasks/step-6/progress-details.md

