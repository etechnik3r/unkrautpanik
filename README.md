# 🌿 Merles Unkrautpanik

> **Survival-Clicker im Browserfenster** – Rette den Hof vor dem Unkraut, bevor alles zugewuchert ist!

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Desktop_%26_Mobile-4CAF50)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 🎮 Spielidee

Ein Pflasterhof wird von Unkraut überrannt. Du jätest dich durch die Jahreszeiten, sammelst Kombos und hältst den Hof frei, so lange es geht. Bei 100 % Verwucherung ist Schluss.

**[▶️ Jetzt spielen](https://etechnik3r.github.io/unkrautpanik/unkrautpanik.html)**

---

## ✨ Features

| Feature | Details |
|---|---|
| **Realistische Draufsicht** | Prozedural gemaltes Pflaster im Läuferverband, Rasen, Blumentöpfe, Laubschatten, Schlagschatten |
| **3 Schwierigkeitsgrade** | Sonntagsgärtner (Sandstein) · Schrebergarten-Schreck (Klinker) · Unkraut-Apokalypse (Anthrazit) |
| **11 Unkräuter** | Tauchen nach und nach auf, teils mit eigenen Regeln (Löwenzahnwurzel, stachelige Distel, rankender Efeu, brennende Brennnessel, zähes Moos) |
| **4 Jahreszeiten** | Eigene Optik und Regeln: Sommer lädt mehr Energie, Herbstregen beschleunigt, Winter ist zum Aufräumen da |
| **Kombos** | Schnelles Jäten bringt bis zu 4-fache Punkte |
| **Besucher** | Goldenes Kleeblatt (Energie, Wuchsstopp oder doppelte Punkte) und wühlender Maulwurf |
| **3 Werkzeuge** | Hand · Kratzer (2×2 Felder, samt Wurzel) · Besen (wischen) |
| **4 Superwaffen** | Abfackeln · Essig · Motorbürste · Giftspritze |
| **Trophäen & Bestwerte** | 12 Errungenschaften, Bestwert je Schwierigkeitsgrad (`localStorage`) |
| **Prozedurale Sounds** | Web Audio API mit Lautstärkeregler |
| **Desktop & Mobil** | Maus, Finger, Hoch- und Querformat; das Feld dreht sich mit |
| **Zero Dependencies** | Keine Frameworks, keine externen Assets – eine einzige HTML-Datei |

---

## 🚀 Installation & Start

```bash
# Repository klonen
git clone https://github.com/etechnik3r/unkrautpanik.git
cd unkrautpanik

# Datei im Browser öffnen – fertig!
open unkrautpanik.html        # macOS
xdg-open unkrautpanik.html    # Linux
start unkrautpanik.html       # Windows
```

Alternativ: Datei direkt per **Drag & Drop** in den Browser ziehen.

Für **GitHub Pages**: Repository-Settings → Pages → Branch `main` → Ordner `/ (root)` → Save.

---

## 🎯 Steuerung

| Taste | Aktion |
|---|---|
| **Klick / Tippen** | Werkzeug benutzen |
| **Halten + Ziehen** | Mit dem Besen wischen, Motorbürste führen |
| **1 / 2 / 3** | Hand / Kratzer / Besen |
| **Q** | Abfackeln |
| **W** | Essig (dann Feld wählen) |
| **E** | Motorbürste (dann Feld wählen) |
| **R** | Giftspritze (dann Feld wählen) |
| **P / Esc** | Pause / Fortsetzen (Esc entschärft zuerst eine gewählte Superwaffe) |
| **M** | Ton an/aus |

Auf dem Handy liegen alle Werkzeuge als Tasten am Bildschirmrand.

---

## ⚙️ Balancing & Konfiguration

Alle Spielparameter stehen am Anfang des `<script>`-Blocks:

- `CONFIG`: Kosten, Kombo, Jahreszeitenlänge, Punkte
- `DIFFICULTIES`: Keimrate (`spawn`), Wachstum (`tick`), Steigerung pro Sekunde (`ramp`), Verlustgrenze (`limit`)
- `SEASONS`: Faktoren je Jahreszeit
- `WEEDS`: Häufigkeit (`w`) und erste Jahreszeit (`from`) jeder Pflanze

Die Spiellogik rechnet in echter Zeit und läuft auf 60- und 120-Hz-Displays gleich schnell.

---

## 🗺️ Roadmap (Ideen)

- [x] Neue Unkraut-Typen nach Zeit freischalten
- [x] Highscore-Persistenz und Pause
- [x] Jahreszeiten
- [x] Lautstärkeregler
- [ ] Mehrere Hof-Layouts / Level
- [ ] Multiplayer-Modus (geteiltes Feld)

---

## 📄 Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).

---

<p align="center">
  Made with 🌿 and too much ☕
</p>
