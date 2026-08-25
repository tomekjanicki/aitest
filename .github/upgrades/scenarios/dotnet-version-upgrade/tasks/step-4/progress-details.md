# progress-details for step-4

Wykonane działania:
- Utworzono backup marker: PocWebApplication.csproj.bak
- Zaktualizowano plik: PocWebApplication.csproj → SDK-style (Project Sdk="Microsoft.NET.Sdk.Web")
- Ustawiono <TargetFramework>net10.0</TargetFramework>
- Dodano przykładową referencję PackageReference: Newtonsoft.Json 13.0.4

Wynik budowania (pierwsza próba):
- dotnet build zakończył się niepowodzeniem z 21 błędami.
- Błędy dominujące: brak przestrzeni nazw System.Web (System.Web.Mvc, System.Web.Routing, System.Web.Optimization), zduplikowane atrybuty AssemblyInfo (wynik kompilacji AssemblyInfo generowanego przez SDK + istniejącego Properties/AssemblyInfo.cs), brak typów Controller/ActionResult itp.

Najważniejsze następne kroki:
1. Usunąć lub zaktualizować plik Properties/AssemblyInfo.cs (uniknąć dublowania atrybutów generowanych przez SDK) lub wyłączyć generowanie AssemblyInfo w csproj.
2. Zaplanować migrację zależności System.Web / MVC do ASP.NET Core (krok 6). W międzyczasie pozostawić funkcjonalność webową w oddzielnym projekcie side-by-side.
3. Przenieść entries z packages.config do PackageReference i zaktualizować wersje pakietów (step-5).
4. Zidentyfikować i naprawić źródła używające System.Web (BundleConfig.cs, RouteConfig.cs, FilterConfig.cs, Global.asax.cs, kontrolery i widoki).

Szczegóły błędów zostały wyświetlone w konsoli build i zapisane w assessment.md.

Dalsze kroki: przejść do step-5: aktualizacja pakietów NuGet.
