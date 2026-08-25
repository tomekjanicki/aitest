# Plan migracji PocWebApplication do .NET 10

## Overview

**Target**: PocWebApplication → net10.0
**Scope**: Migracja pojedynczego projektu webowego (.NET Framework 4.8) do .NET 10, konwersja projektu do SDK-style, aktualizacja pakietów NuGet, oraz migracja elementów ASP.NET do ASP.NET Core.

## Tasks

### step-1: Inventory assessment
Przejrzeć assessment.md i zidentyfikować wszystkie projekty i pakiety wymienione jako niekompatybilne — utworzyć inventory (pliki i konkretne zależności).

**Done when**: Lista projektów/pakietów i plików problemowych zapisana w tasks/step-1/task.md.

---

### step-2: Decide migration strategy
Zdecydować strategię migracji aplikacji webowej: "side-by-side" (rekomendowane) lub "in-place".

**Done when**: Użytkownik potwierdzi strategię i zapis w scenario-instructions.md.

---

### step-3: Prepare Git branch / checkpoint
Utworzyć kopię zapasową i zapewnić gałąź roboczą zgodnie z ustawieniami (użycie bieżącej gałęzi master).

**Done when**: Stan repozytorium zapisany (commit lub stash) oraz punkt kontrolny utworzony.

---

### step-4: Convert csproj to SDK-style + set TFM
Przekonwertować PocWebApplication.csproj do SDK-style i ustawić TargetFramework na net10.0.

**Done when**: csproj jest w formacie SDK, TFM=net10.0 w pliku projektu.

---

### step-5: Update NuGet packages
Zaktualizować niekompatybilne pakiety NuGet do wersji kompatybilnych z net10.0 lub znaleźć zamienniki.

**Done when**: Wszystkie pakiety wymagające aktualizacji mają zaktualizowane wersje lub udokumentowane alternatywy.

---

### step-6: Migrate ASP.NET features to ASP.NET Core
Migracja Global.asax, routing, filtry, bundling i inne zależności System.Web do ASP.NET Core.

**Done when**: Aplikacja uruchamia się i krytyczne ścieżki działają w środowisku ASP.NET Core.

---

### step-7: Build & fix warnings
Zbudować rozwiązanie i naprawić wszystkie błędy i ostrzeżenia w zmodyfikowanych projektach.

**Done when**: Rozwiązanie buduje się bez błędów i bez ostrzeżeń dla zmodyfikowanych projektów.

---

### step-8: Run tests
Uruchomić testy jednostkowe i integracyjne; naprawić niepowodzenia.

**Done when**: Wszystkie dostępne testy przechodzą pomyślnie.

---

### step-9: Manual validation
Ręczna weryfikacja krytycznych scenariuszy aplikacji (routing, logowanie, CRUD).

**Done when**: Krytyczne scenariusze potwierdzone manualnie.

---

### step-10: Finalize and commit
Uporządkować konfiguracje, usunąć niepotrzebne binding redirects, zaktualizować dokumentację i wykonać finalny commit.

**Done when**: Wszystkie zmiany skonsolidowane i zatwierdzone zgodnie ze strategią commitów.
