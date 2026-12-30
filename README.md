# PiTree

Startseite für meinen Raspberry Pi: alle Projekte auf einen Blick, wie ein Linktree fürs Heimnetz.

![PiTree: eine grüne Platine, auf der jedes Projekt ein Chip ist](docs/pitree.png)

Eine einzelne HTML-Seite ohne Framework und ohne Build, ausgeliefert von nginx in Docker.

## Starten

Auf dem Pi, im Projektordner:

```sh
sudo docker compose up -d
```

Dann `http://raspberry.local:8088` öffnen. Wird der Name nicht gefunden, geht auch `http://<pi-ip>:8088`.

## Projekt hinzufügen

In [site/index.html](site/index.html) eine `<li>`-Zeile kopieren, Link und Texte anpassen und `--i` um eins hochzählen:

```html
<li style="--i:6"><a class="ic" href="http://raspberry.local:1234/"><span class="name">Name</span><span>Kurze Beschreibung</span><span class="addr">:1234</span></a></li>
```

Links auf `http://raspberry.local` passen sich automatisch an, wenn die Seite über die IP geöffnet wird.
Ein Neustart ist nicht nötig, Seite neu laden reicht.

## Lizenz der Schrift

Barlow Semi Condensed, [SIL Open Font License](site/fonts/OFL.txt).
