# EN 16931 Testdateien: ZUGFeRD 2.3 & XRechnung 3.0

Eine kompakte, frei nutzbare Sammlung fiktiver Musterrechnungen zum Testen von **E-Rechnungs-Viewern, Validatoren, ERP-Importen** (z. B. DATEV, Lexware, Lexoffice) und eigenen Parsern.

Alle Daten (Firmennamen, Adressen, Steuernummern, E-Mail-Adressen) sind **vollständig fiktiv**. Die IBANs und die verwendete Leitweg-ID sind syntaktisch gültig (Prüfziffer nach MOD-97 geprüft), gehören aber zu keinem realen Konto und keiner realen Behörde. **Keine echte Zahlungsaufforderung.**

---

## Übersicht der Testdateien

### 1. ZUGFeRD 2.3 / Factur-X (PDF/A-3b + eingebettete `factur-x.xml`)

| Datei | Szenario | Rechnungsnr. | Betrag | Geprüfte Besonderheiten |
| :--- | :--- | :--- | :--- | :--- |
| `zugferd/zugferd-2.3-b2b-19-ust.pdf` | B2B-Dienstleistung (Standard) | `RE-2026-1042` | `1.428,00 €` brutto | Regelsteuersatz `19 %` (Kat. `S`), `USt-IdNr.`, `Käuferreferenz` (`EINKAUF-2026-08`), reines EN-16931-Profil |
| `zugferd/zugferd-2.3-kleinunternehmer-19ustg.pdf` | Kleinunternehmer (`§ 19 UStG`) | `KU-2026-018` | `800,00 €` | Steuerkategorie `E` (`0 %`), `Steuernummer` (`BT-32`), Pflichthinweis nach `§ 19 UStG` (`BT-120`) |
| `zugferd/zugferd-2.3-handwerk-anzahlung.pdf` | Handwerk: Lohn, Material & Anzahlung | `HW-2026-087` | `773,50 €` brutto<br>`573,50 €` offen | Einheiten `HUR` / `MTR` / `H87`, getrennte Lohn-/Materialpositionen, Abschlagszahlung (`BT-113` = `200,00 €`, daher `BT-112 ≠ BT-115`) |

### 2. XRechnung 3.0.2 (Reines XML)

| Datei | Syntax | Rechnungsnr. | Betrag | Zweck |
| :--- | :--- | :--- | :--- | :--- |
| `xrechnung/xrechnung-3.0-b2b-19-ust-cii.xml` | UN/CEFACT CII | `RE-2026-1042` | `1.428,00 €` | Gültige XRechnung 3.0 mit Leitweg-ID `04011000-1234512345-06` (`BT-10`) |
| `xrechnung/xrechnung-3.0-b2b-19-ust-ubl.xml` | OASIS UBL 2.1 | `RE-2026-1042` | `1.428,00 €` | Identischer Geschäftsfall in UBL-Syntax zum Abgleich beider Parser-Pfade |

### 3. Negativ-Testfall (Absichtlich fehlerhaft)

| Datei | Syntax | Enthaltene Fehler | Erwartetes Validator-Verhalten |
| :--- | :--- | :--- | :--- |
| `xrechnung/fehler-testfaelle/xrechnung-3.0-fehler-test-cii.xml` | UN/CEFACT CII | **1.** `BuyerReference` (`BT-10`) fehlt<br>**2.** `LineTotalAmount` (`BT-106`) ist `1.150,00` statt `1.200,00` | Meldet `BR-DE-15` (fehlende Käuferreferenz) und `BR-CO-10` (Positionssumme ≠ `BT-106`, Diff. `−50,00 €`); strenge Prüfregeln melden zusätzlich `BR-CO-13` |

---

## Schnell im Browser ansehen & prüfen (ohne Cloud-Upload)

Wenn Sie die Dateien ohne lokale Java-Installation (z. B. KoSIT-Validator oder Quba-Viewer) direkt inspizieren möchten, können Sie die Samples lokal im Browser öffnen und prüfen:

- **[ERechnungTool (erechnungtool.com)](https://erechnungtool.com/)** – 100 % clientseitiger E-Rechnungs-Viewer, Validator & Lesekopie-Export direkt im Browser (kein Server-Upload, kein AV-Vertrag nötig).
- Weiterführende Informationen & Vorlagen: [ZUGFeRD-Beispiel](https://erechnungtool.com/zugferd-beispiel) · [E-Rechnung prüfen](https://erechnungtool.com/e-rechnung-pruefen)

> **Hinweis zu den Testdateien:** Diese Sammlung dient zu Entwicklungs- und Testzwecken und stellt keine Steuer- oder Rechtsberatung dar. Die PDF/XML-Dateien wurden strukturell geprüft (UTF-8, Summenregeln, MOD-97-Prüfziffern). Für formelle Konformitätsnachweise empfehlen wir zusätzlich einen Abgleich mit den offiziellen KoSIT-/FeRD-Werkzeugen.

---

## Lizenz

Veröffentlicht unter **CC0 1.0 Universal (Public Domain)** – frei verwendbar, veränderbar und in eigene Test-Suites integrierbar (auch kommerziell). Pull Requests für weitere Praxis-Szenarien (z. B. Reverse Charge `AE`, innergemeinschaftliche Lieferung `K`, Gutschrift `381`) sind willkommen.
