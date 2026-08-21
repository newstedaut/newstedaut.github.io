# newstedaut.github.io — Quantum Glitch

Entwickler-Website für die Android-Spiele unter der AdMob-Publisher-ID
`pub-5082194500456768`.

**Der eigentliche Zweck ist `app-ads.txt`.** Google sucht diese Datei auf der
Wurzeldomain der Website, die im Play-Store-Eintrag als Entwickler-Website
hinterlegt ist. Ohne sie können Werbekäufer nicht prüfen, dass AdMob die
Anzeigenplätze verkaufen darf — etliche bieten dann nicht mit, was den eCPM
dauerhaft drückt. Eine Google Site kann das nicht leisten: fremde Wurzeldomain,
keine Dateien unter festem Pfad.

Prüfen: AdMob → Apps → app-ads.txt. Google liest die Datei alle paar Tage neu,
die Bestätigung kann also ein bis zwei Tage dauern.

`index.html` ist bewusst ohne Bilddateien gebaut — die Spielsymbole sind CSS.
Das Repository bleibt klein und hängt an keiner Store-Grafik, die sich ändert.
