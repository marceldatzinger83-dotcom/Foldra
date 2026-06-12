# 📸 Foldra – Kurzübersicht

**Foldra** ist eine unauffällige macOS-Menüleisten-App, die deinen Schreibtisch und deinen Downloads-Ordner automatisch sauber hält. Sobald dort eine neue Datei landet, wird sie im Hintergrund blitzschnell sortiert.

### Hauptfunktionen
* **🔒 100 % Lokal & Sicher:** Alle Prozesse – inklusive der Texterkennung (OCR) und der Datei-Analyse – laufen komplett lokal auf deinem Mac. Es werden **keine Daten** auf externe Server geladen.
* **Echtzeit-Sortierung:** Überwacht deine Ordner und sortiert Bilder, PDFs und Word-Dokumente sofort beim Ablegen.
* **Lokale Texterkennung (OCR):** Liest Texte auf Screenshots und Dokumenten direkt über die Apple-eigene On-Device AI aus, um sie passend zuzuordnen.
* **Eigene Regeln:** Erstelle im Dashboard Filter nach Dateityp oder Keywords, um festzulegen, welche Datei in welchem Ordner landet.
* **Smarter Automatik-Modus:** Greift keine eigene Regel, sortiert Foldra die Dateien automatisch in Kategorien wie *Coding*, *Finanzen*, *Kommunikation* oder *Allgemein*.
* **Automatische JPEG-Kompression:** Konvertiert große macOS-PNG-Screenshots in JPEGs und spart bis zu 80 % Speicherplatz.
* **Intelligente Zwischenablage:** Screenshots landen sofort im Zwischenspeicher und lassen sich per `Cmd + V` überall einfügen (sowohl als Datei im Finder als auch direkt als Bild in Apps wie Slack oder WhatsApp).

### Pro-Features
* **Word-zu-PDF-Konverter:** Wandelt `.docx`-Dateien beim Ablegen vollautomatisch im Hintergrund in fertige PDFs um.
* **⚡ Ghost-Mode:** Screenshots werden kopiert und **sofort gelöscht**. Foldra behält sie nur für 60 Sekunden in einem versteckten Zwischenlager, damit das Einfügen klappt – danach sind sie komplett weg. Dein Schreibtisch bleibt absolut leer.

### ⚠️ Wichtiger Hinweis zur Einrichtung
* **Wenn sich die App nicht öfnnen lässt:** xattr -cr /.... drag and drop die App in das terminal
* **LibreOffice benötigt:** Für die perfekte Word-zu-PDF-Konvertierung (High-Fidelity) nutzt die App im Hintergrund LibreOffice. Lade dir einfach die kostenlose macOS-Version (Intel oder Apple Silicon) herunter und ziehe sie in deinen Programme-Ordner. Gibt es kein LibreOffice, nutzt die App automatisch ein einfacheres, macOS-internes System als Fallback.
