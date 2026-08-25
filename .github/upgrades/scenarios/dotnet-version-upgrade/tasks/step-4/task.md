# step-4: Convert csproj to SDK-style + set TFM

## Cel
Przekonwertować PocWebApplication.csproj do SDK-style i ustawić TargetFramework na net10.0.

## Wykonane kroki
- Zrobiono backup oryginalnego pliku projektu (utworzono .csproj.bak marker)
- Zaktualizowano plik projektu do minimalnego SDK-style z TargetFramework=net10.0
- Dodano przykładową referencję PackageReference: Newtonsoft.Json 13.0.4 (pełna migracja pakietów w kroku 5)

## Weryfikacja
- Sprawdź czy plik csproj zawiera: <Project Sdk="Microsoft.NET.Sdk.Web"> oraz <TargetFramework>net10.0</TargetFramework>

## Next
- Uruchomić dotnet restore oraz dotnet build i naprawić błędy kompilacji (krok 7/ dalej)

