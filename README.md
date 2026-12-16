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

Die Startseite zeigt Chroma Chain und Balloon Pop mit ihren Play-Links. Sankt Glitchen verweist auf den geschlossenen Test. Solange er geschlossen ist, bleibt der Hinweis auf die nötige Einladung sichtbar.

Die Startseite verwendet bei deutscher Browsersprache die deutschen Texte aus den data-de-Attributen. Ohne JavaScript bleibt Englisch verfügbar. Teilen lassen sich beispielsweise [die deutsche Testkarte](https://newstedaut.github.io/?lang=de#sankt-glitchen) und [die englische Spielübersicht](https://newstedaut.github.io/?lang=en). Der Sprachwechsel speichert keine persönliche Einstellung.

Die Medien liegen in img/. Das Chroma-Chain-Video lädt erst auf Abruf. Bei Änderungen beide Sprachen, die drei Play-Ziele, die mobile Ansicht und die unveränderte app-ads.txt prüfen.
