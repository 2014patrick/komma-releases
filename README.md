<p align="center"><img src="komma.png" width="120" alt="Komma"></p>

<h1 align="center">komma,</h1>
<p align="center"><b>Jedes Komma am richtigen Platz.</b><br>Rechtschreib-, Grammatik- und Stilprüfung für Deutsch – 100 % lokal auf deinem PC.</p>

---

Dieses Repository enthält nur die **veröffentlichten Versionen** von Komma (Ordner *Releases*).
Komma lädt Updates von hier automatisch und installiert sie nur, wenn die digitale Signatur stimmt.

## Download

Neueste Version: **Releases → `Komma.exe`** herunterladen und starten. Keine Installation nötig;
Komma legt seine Daten im Ordner `Komma-Daten` direkt neben der exe ab.

Beim allerersten Start einer heruntergeladenen Datei kann Windows SmartScreen fragen
(«Weitere Informationen» → «Trotzdem ausführen»). Danach nicht mehr.

## Was jedes Release enthält

| Datei | Zweck |
|---|---|
| `Komma.exe` | Das Programm (Windows 10/11, 64 Bit) |
| `komma-update.json` | Version, Grösse und SHA-256 der exe |
| `komma-update.json.sig` | Ed25519-Signatur des Manifests |

Öffentlicher Update-Schlüssel (in Komma einkompiliert):
`6Tup6yVJ+qWoqCN6bU6Fp0rKdNZeqqPUIUgQpaB5Kt0=`

## Datenschutz

Komma prüft deinen Text ausschliesslich lokal. Die einzige Internetverbindung ist die Update-Abfrage
an GitHub – dabei wird kein Text übertragen. Kein Konto, keine Cloud, keine Telemetrie.

---

Komma ist ein Produkt von **Sphere Interactive**. Prüf-Engine: LanguageTool (LGPL 2.1).
