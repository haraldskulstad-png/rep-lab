# REP//LAB – GitHub Pages

En mobiltilpasset treningslogg med seks økter, avkrysning, stoppeklokke, timecap og historikk. Appen fungerer uten konto og lagrer på enheten.

## Publisering (uten terminal)

1. Opprett et nytt GitHub-repository (for eksempel `rep-lab`).
2. Pakk ut ZIP-filen og last opp **innholdet** i mappen til repositoryets toppnivå via **Add file → Upload files**. `index.html` må ligge i roten, ikke i en undermappe.
3. Trykk **Commit changes**.
4. Under **Settings → Pages → Build and deployment** velger du **Deploy from a branch**, `main` og `/(root)`. Trykk **Save**.
5. Etter publisering ligger appen vanligvis på `https://BRUKERNAVN.github.io/rep-lab/` (bytt ut BRUKERNAVN og eventuelt repo-navnet).
6. Åpne nettadressen i Safari på iPhone og velg **Del → Legg til på Hjem-skjerm → Åpne som webapp** hvis valget finnes.

## Funksjoner

- 6 standardøkter: Monster Workout, 300 Workout, Fight Gone Bad, Cindy, Fran, Murph.
- Mobiltilpasset loggføring, tidtaking, timecap, Rx/tilpasset og resultat.
- Lokal historikk i `localStorage` med JSON-sikkerhetskopi og CSV-eksport.
- Manifest, iPhone-ikon og service worker som lagrer appfilene for senere offline-bruk.

## Viktig om data

Treningshistorikken er **ikke** lagret på GitHub. Den ligger lokalt i Safari/hjemskjermappen på enheten. Historikk deles ikke automatisk mellom ulike nettlesere, enheter, URL-adresser eller installasjoner. Ta regelmessig JSON-sikkerhetskopi under **Data**. En app lagt til på Hjem-skjermen har egen lagring, atskilt fra Safari: installer først, og logg deretter bare i hjemskjermappen. Ved bytte fra tidligere HTML-fil er det ikke garantert at eksisterende data følger med; eksporter og importer ved behov.

Appfilene er offentlige hvis du publiserer på GitHub Pages, men lokal treningshistorikk blir ikke automatisk publisert.

## Oppdateringer

Bytt ut `index.html` og andre endrede filer. `index.html` hentes fra nettet først og oppdateres automatisk når du er online. Endrer du ikoner eller manifest, oppdater `CACHE`-navnet øverst i `sw.js` slik at de nye filene hentes. Behold `KEY='replab.v1'` i appen om du vil videreføre eksisterende lokale logger.

## Struktur

```
index.html
manifest.webmanifest
sw.js
.nojekyll
icons/icon-192.png
icons/icon-512.png
icons/apple-touch-icon.png
README.md
```
