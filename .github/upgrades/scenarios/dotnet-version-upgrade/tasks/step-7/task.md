# step-7: Build & fix warnings

## Cel
Zbudować rozwiązanie i naprawić wszystkie błędy i ostrzeżenia w zmodyfikowanych projektach. Traktować ostrzeżenia jak błędy.

## Plan
1. Uruchomić `dotnet build` dla całego rozwiązania.
2. Zidentyfikować błędy i ostrzeżenia związane z projektem PocWebApplication (net10.0) oraz nowym projektem PocWebApplication.Core.
3. Naprawić duplikaty AssemblyInfo (wykonane) i błędy związane z System.Web przez przeniesienie funkcjonalności do projektu Core (częściowo wykonane).
4. Dla pozostałych ostrzeżeń — poprawić lub wyeliminować.

**Done when**: Całe rozwiązanie buduje się bez błędów, a zmodyfikowane projekty nie mają ostrzeżeń.
