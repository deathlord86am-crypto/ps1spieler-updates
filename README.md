# PS1-Spieler – Updates

Diese Ablage liefert die automatischen Updates der Android-App **PS1-Spieler**.
Die App liest `update.json`, lädt die dort genannte APK, prüft den SHA-256-Fingerabdruck
und installiert sie nur, wenn sie mit demselben Schlüssel signiert ist wie die installierte App.

- `update.json` – aktuelle Version, Dateiname, SHA-256, Neuerungen
- `PS1-Spieler-<version>-<code>.apk` – die App
- `quellcode/` – Quellcode der App (ohne Signierschlüssel)

Signierschlüssel (SHA-256 des Zertifikats): `e9328b493297a0ca493cbdaf2f2dcf90e17463828644bf4614ac0602ee28b20f`

Die App enthält **keine Spiele**. Verwende nur Spiele, die du selbst besitzt.

## Lizenzen
Enthält [EmulatorJS](https://github.com/EmulatorJS/EmulatorJS) (GPL-3.0) und den Emulator-Kern
PCSX ReARMed (GPL-2.0) sowie die Schriften Orbitron und Chakra Petch (SIL Open Font License).
Der vollständige Quellcode jeder Version liegt im Ordner `quellcode/`.
