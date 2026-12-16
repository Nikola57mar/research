# Research – Nikola Marinković

Statična spletna stran za GitHub Pages.

## Namestitev

1. Razširi ZIP. V repozitorij `Nikola57mar/research` naloži vsebino ZIP-a (datoteke in mape na najvišji ravni, ne dodatne zunanje mape).
2. Zamenjaj testni `index.html`. Če že obstaja datoteka CNAME, jo ohrani: njena edina vrstica mora biti `research.nikolamarinkovic.si`.
3. Potrdi spremembe na veji `main`. GitHub Pages naj ostane nastavljen na main / (root).
4. Na zavihku Actions počakaj na uspešno objavo in odpri https://research.nikolamarinkovic.si/.

DNS zapisov, glavnega portfolia in e-pošte ne spreminjaj.

## Dodajanje raziskav

Kopiraj mapo `raziskave/ai-kot-zaupnik/`, jo preimenuj, prilagodi naslov, canonical URL, opise in vsebino. V korenskem index.html kopiraj kartico raziskave (article) in popravi besedilo ter povezavo.

Stran že vsebuje razdelke za članek, karusel, anketo, znanstvene vire in povratne informacije. Trenutno so prazni z označbo, da je vsebina v pripravi. Karusel, grafikoni in Google Forms se dodajo, ko so pripravljeni dejanski materiali in povezava. Ne objavljaj osebnih podatkov anketirancev v javni repozitorij; za grafikone uporabi agregirane in anonimizirane podatke. Pri Google Forms izključi zbiranje e-poštnih naslovov, preveri omejitev dostopa in jasno opiši obdelavo podatkov.

## Vizualna identiteta

Originalna paleta in pisavi iz portfolia:
- ozadje #2b3517
- površina #364320
- besedilo #efebd8
- sekundarno besedilo #b9b99a
- zlati poudarek #d4af37
- Bricolage Grotesque in IBM Plex Sans

Originalni logotip in favicon v assets/. Google Fonts uporablja enako zunanjo povezavo kot portfolio; če nista dostopni, se uporabita sistemski pisavi. Za začetno strukturo JavaScript ni potreben.
