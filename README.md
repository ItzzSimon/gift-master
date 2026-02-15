# gift-master

Django Web-App für Geschenkverwaltung - deployed auf Azure App Service.

### Voraussetzungen

**Python 3.8 oder höher muss installiert sein.**
Download von [python.org](https://www.python.org/downloads/)

Prüfen: `python --version`

### Setup beim ersten Klonen

1. Repository klonen und in das Verzeichnis wechseln:
```bash
git clone <repository-url>
cd gift-master
```

2. Virtual Environment erstellen:
```bash
python -m venv venv
```

3. Virtual Environment aktivieren:

**PowerShell:**
```powershell
.\venv\Scripts\Activate.ps1
```

4. Dependencies installieren:
```bash
pip install -r requirements.txt
```

Dies installiert Django und alle benötigten Pakete.

5. Datenbank initialisieren (nur beim ersten Mal):
```bash
python manage.py migrate
```

6. Development Server starten:
```bash
python manage.py runserver
```


Der Server läuft auf localhost: **http://127.0.0.1:8000/**



### Hinweis zur Frontend-Entwicklung

**HTML-Struktur:**
- Alle HTML-Dateien gehören in den Ordner `templates/`
- Beispiel-Startseite: `templates/index.html`

**CSS-Styling:**
- Alle Styles gehören in `static/css/style.css`
- (nicht status.css verwenden - die ist für die System-Status-Seite)

### Workflow

1. Server starten (falls nicht läuft): `python manage.py runserver`
2. Dateien bearbeiten (`templates/index.html` oder `static/css/style.css` oder neue html zu templates hinzufügen)
3. Browser refreshen (F5)
4. Änderungen committen und pushen

**Hinweis:** Das Virtual Environment muss immer aktiviert sein, bevor der Server gestartet wird.

---

## Contributing


**WICHTIG: Niemals direkt auf den main-Branch pushen!**

Der main-Branch ist mit Azure verbunden und löst automatisch ein Deployment auf die Produktionsumgebung aus. Alle Änderungen müssen über Pull Requests laufen.

### Arbeiten mit Feature-Branches

1. **Neuen Branch erstellen:**
```bash
git checkout -b frontend-feature-name
```

2. **Änderungen lokal durchführen:**
- Code bearbeiten (HTML in `templates/`, CSS in `static/css/style.css`)
- Lokal testen mit `python manage.py runserver`
- Im Browser prüfen: http://127.0.0.1:8000/

3. **Änderungen committen:**
```bash
git add .
git commit -m "Beschreibung der Änderungen"
```

4. **Branch pushen:**
```bash
git push origin frontend-feature-name
```

### Pull Request (PR) erstellen

1. Gehe auf GitHub zum Repository
2. Klicke auf "Compare & pull request"
3. Stelle sicher, dass der PR gegen den **main-Branch** geht
4. Füge eine Beschreibung hinzu:
   - Was wurde geändert?
   - Welche Dateien sind betroffen?
5. Erstelle den Pull Request

### Review-Prozess

- Alle Pull Requests werden von Niklas geprüft
- Änderungen werden erst nach Freigabe in den main-Branch gemerget
- Nach Freigabe: Automatisches Deployment auf Azure

### Checkliste vor dem Pull Request

Stelle sicher, dass:

- [ ] Code lokal getestet wurde (`python manage.py runserver`)
- [ ] Seite im Browser funktioniert (http://127.0.0.1:8000/)
- [ ] Änderungen nur die gewünschten Dateien betreffen
- [ ] Branch ist aktuell mit main (`git pull origin main`)

**Niemals auf main pushen - immer über Pull Requests arbeiten!**

---

### Troubleshooting

**Server startet nicht:**
- Virtual Environment aktiviert? (sollte `(venv)` im Terminal zeigen)
- Dependencies installiert? Führe `pip install -r requirements.txt` aus

**Änderungen werden nicht angezeigt:**
- Hard Refresh im Browser: Strg+F5 (Windows) oder Cmd+Shift+R (Mac)
- Server neu starten

**Python nicht gefunden:**
- Versuche `python3` statt `python`
- Python muss installiert und im PATH sein