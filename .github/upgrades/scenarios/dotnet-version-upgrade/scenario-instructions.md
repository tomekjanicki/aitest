# dotnet-version-upgrade

## Preferences
- **Flow Mode**: Automatic
- **Target Framework**: net10.0

## Strategy
- **Migration Approach**: side-by-side (nowy projekt ASP.NET Core obok istniejącego projektu)

## Decisions
- **Migration strategy confirmed**: side-by-side — użytkownik potwierdził wybór podczas etapu planowania

## Source Control
- **Source Branch**: master
- **Working Branch**: use current branch (master)
- **Pending changes**: Commit (domyślnie) — wszystkie niezatwierdzone zmiany zostaną zatwierdzone przed rozpoczęciem
- **Commit Strategy**: Single Commit at End
- **Branch Sync**: Auto (Merge)

## Notes
- Repozytorium: praca na branchu master zgodnie z wyborem użytkownika
- Kontekst: Projekty w rozwiązaniu aktualnie targetują .NET Framework 4.8; migracja może wymagać konwersji projektów i modyfikacji kodu zależnego od platformy .NET Framework.
