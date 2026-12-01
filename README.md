# PixiePhone – Releases

Signierte Pakete der PixiePhone-App (A!ley Pixie) und die Update-Datei, die die Handys nachts abfragen.
Quellcode liegt hier nicht.

**Update-Adresse der Handys:** `https://openminded-labs.de/pixie/update.json` → leitet auf `update.json` des neuesten Releases.

## Echtheit prüfen

Jedes Paket ist mit dem PixiePhone-Schlüssel signiert. Android installiert ein Update nur, wenn der Schlüssel passt;
die App prüft zusätzlich Prüfsumme und Fingerabdruck, bevor sie installiert.

```
Zertifikat SHA-256: 5A:5C:23:14:37:A3:63:64:94:20:FC:54:D9:60:0F:0F:CD:5C:74:2F:88:8B:80:74:AF:FE:50:BE:DF:E1:6B:FF
DN: CN=PixiePhone, O=OpenMinded Labs, C=DE
```

```bash
apksigner verify --print-certs pixie-<version>.apk
```

## Datenschutz

Die Update-Abfrage schickt keine Kennung des Geräts oder Kontos – nur den normalen Abruf einer Datei.

OpenMinded Labs · https://openminded-labs.de
