# step-2: Decide migration strategy

## Cel
Zadecydować strategię migracji aplikacji webowej: "side-by-side" (rekomendowane) lub "in-place".

## Scope Inventory

- Dotyczy projektu: PocWebApplication\PocWebApplication.csproj
- Opcje rozważane:
  - side-by-side — utworzenie nowego projektu ASP.NET Core i migracja kontrolerów/widoków/kontentu do nowego projektu, minimalizując przestoje
  - in-place — bezpośrednia konwersja istniejącego projektu do SDK-style i migracja kodu w miejscu

**Wybrana opcja**: side-by-side (użytkownik potwierdził)

**Done when**: Strategia zapisana w scenario-instructions.md (potwierdzone) i tasks/step-2/progress-details.md zawiera zapis decyzji.

## Źródło
- assessment.md
- plan.md
