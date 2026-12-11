# Jarvis Drive – privat APK-signering (utan Google Play)

## Syfte
Installera framtida uppdateringar av `com.jarvisdrive.alpha02` med samma privata signeringsnyckel. Detta kräver inget Google Play-utvecklarkonto. Signering garanterar inte att Play Protect godkänner appen.

## Säkerhetsprincip
Nyckeln ska skapas lokalt av ägaren och aldrig delas i chatt, GitHub-kod, issues eller byggloggar. Spara krypterad säkerhetskopia och lösenord separat. Äldre debug-signerade APK:er kan **inte** uppgraderas direkt till en ny privat signerad APK med samma paketnamn; de måste avinstalleras först, vilket kan radera appdata.

## Skapa nyckeln lokalt (på dator med Java JDK)
```sh
keytool -genkeypair -v -keystore jarvis-private-upload.jks -alias jarvis-private -keyalg RSA -keysize 3072 -validity 10000
```
Välj ett starkt lösenord och förvara filen utanför GitHub-repot. Använd aldrig en existerande personlig nyckel som redan delas av andra appar.

## Bygg privat signerad APK lokalt
- Kontrollera att `app/build.gradle` använder rätt `applicationId` och versionCode; projektets nuvarande CI-workflow ändrar ID till `com.jarvisdrive.alpha02` temporärt och skapar en **debug**-APK.
- Använd en separat signerad release-buildkonfiguration, inte det nuvarande debug-jobbet. Originalprojektets CI-releasekonfiguration läser `keystore.jks`, `KEYSTORE_PASSWORD`, `KEYSTORE_ALIAS`, `KEYSTORE_ALIAS_PASSWORD`; detta behöver anpassas och verifieras för privat build.
- Signera med samma nyckel vid **varje** uppdatering och öka versionCode. Kontrollera APK med `apksigner verify --verbose --print-certs`.
- Installera endast efter granskning av behörigheter och beroenden. Stäng inte av Play Protect för att installera.

## Nästa tekniska uppgift
Skapa ett separat manuellt GitHub Actions-jobb för signerad privat APK, med skyddad miljö och krypterade secrets (alternativt lokal build). Gör inte detta förrän ägaren valt var nyckeln ska lagras. Undvik att skapa nyckeln i en publik CI-logg.
