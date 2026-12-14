# Ribolovec – klikljiv prototip (Android)

Prototip aplikacije **Ribolovec**, ki starejšim pomaga prepoznati sumljiva sporočila SMS.
Skupina 4, Interaktivno oblikovanje tehnologij, FDV 2026/27.

**Odpri prototip:** https://novakzara.github.io/ribolovec-prototip/

## Scenarij

Persona **Marija (71)** dobi SMS z neznane številke: »Zivjo mama telefon mi je padel v vodo, imam novo stevilko …«.
Ribolovec ga oceni z **9/10 – zelo verjetno prevara**. Marija je še v dvomih, zato pokliče vnuka **Luka**, ki se ne oglasi (veja »Ne«).
Pokliče pomoč Ribolovca, kjer prostovoljka Nina potrdi prevaro. Marija sporočilo izbriše in prijavi SI-CERT-u. Prvi poskus prijave ne uspe, ker ni interneta (stanje napake), drugi uspe.

Dve poti po diagramu poteka (izbira na levi strani ali z `?pot=B` v naslovu):

- **Glavna pot:** Marija je Ribolovcu dovolila branje SMS-ov, zato dobi obvestilo z oceno.
- **Druga pot:** Marija branja ni dovolila, zato odpre Ribolovca in deli zaslon.

## Kaj prototip vsebuje

- Konvencije Androida (Material 3): zgornja vrstica z gumbom nazaj, spodnja navigacija s tremi zavihki, sistemski gumbi nazaj, domov in nedavne aplikacije, sistemska okna za dovoljenja, kratko obvestilo (snackbar).
- Prazno stanje: zavihek *Preverjanja*, preden je preverjeno kakšno sporočilo.
- Stanja napake: prijava brez interneta, Luka se ne oglasi, preklicano deljenje zaslona.
- Ena lestvica povsod: 1–10 z besedami in barvo.
- Ločeni vprašanji: ali je uporabnik odgovoril (izpostavljenost) in ali je poslal denar ali podatke (viktimizacija).
- Nastavitev velikosti besedila in povečave zaslona (gumb Aa).

## Učenje

Zavihek *Učenje* ima šest kratkih lekcij o prevarah. Vsaka se konča s preizkusom s štirimi sporočili. Kdor prepozna vsa štiri, ujame risano ribico, ki se doda v njegov ulov.

## Tehnično

Ena datoteka `index.html` brez knjižnic in brez prijave. Deluje na računalniku (telefon v okvirju) in na telefonu (celozaslonsko).
