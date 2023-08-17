## Setup

Es wird [git](https://git-scm.org) benötigt, um das repository zu klonen. [Node](https://nodejs.org) und NPM sollten ebenfalls auf dem System installiert sein.

```bash
git clone https://github.com/NilsPvR/Gleitzeitkonto-Browser/
cd Gleitzeitkonto-Browser

# npm packages installieren
npm install

# git submodule "Gleitzeitkonto-API" herunterladen
git submodule init
git submodule update
```

Es wird das "rcedit" Package verwendet. Auf anderen Plattformen als Windows wird [Wine](https://winehq.org/) benötigt. Siehe die [Package-Seite](https://www.npmjs.com/package/rcedit).

Nun müssen noch die URLs für die Gleitzeitkonto-Website gespeichert werden. Hierzu in `./Webserver/url.json` die vollständige URL zur internen "Meine Zeitenübersicht"-Seite speichern (gemäß [API-Sepzifikation](https://github.com/julius-boettger/gleitzeitkonto-api#constructor)). In `./Extension/url.json` muss nur der Hauptteil der Adresse gespeichert werden: `"https://abc.cdef.domain.com:1234"`

Mit dem Ausführen des NPM-Scripts 'publishProject' sollte der Webserver und die Erweiterungen unter `./compressed` generiert werden. 