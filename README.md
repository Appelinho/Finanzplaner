# Finanzplaner

Persönliche Haushaltsplanung als installierbare Web-App: Übersicht und Spartipps, Kontoprognose, Vertragsfristen, Solar- und Investitionsrechner.

**Deine Finanzdaten verlassen dein Gerät nicht.** Kontoauszüge (CSV) werden nur im Browser gelesen und nur auf deinem Gerät gespeichert. Die App baut keine Verbindungen zu fremden Servern auf (per Content-Security-Policy gesperrt). Dieses Repository enthält nur den Programmcode und fiktive Beispieldaten.

## Auf Android installieren
1. Die App-Adresse in **Chrome** öffnen.
2. Auf **App installieren** tippen (oben in der App oder im Chrome-Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“).
3. Die App liegt danach im App-Menü und funktioniert auch offline.

Tipp: Unter „Import & Daten“ regelmäßig eine Sicherung speichern.

## Android-App (APK)
`Finanzplaner.apk` ist eine eigene Android-App, die diese Web-App offline mitliefert (Ordner `android/`). Sie hat keine Internet-Berechtigung. GitHub Actions baut die APK ungesigniert, signiert wird außerhalb des Repositorys.
