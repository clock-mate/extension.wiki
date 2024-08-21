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

Nun müssen noch die URLs für die Gleitzeitkonto-Website gespeichert werden. Hierzu in `./Webserver/url.json` die vollständige URL zur internen "Meine Zeitenübersicht"-Seite speichern (gemäß [API-Sepzifikation](https://github.com/julius-boettger/gleitzeitkonto-api#constructor)). In `./Extension/url.json` muss nur der Hauptteil der Adresse gespeichert werden: `"https://abc.cdef.domain.com:1234"`

Mit dem Ausführen des NPM-Scripts 'publishProject' sollte der Webserver und die Erweiterungen unter `./compressed` generiert werden. 

## Dev branch setup
Es wird [git](https://git-scm.org) benötigt, um das repository zu klonen. [Node](https://nodejs.org) und NPM (oder bevorzugter andere Package Manager) müssen ebenfalls auf dem System installiert sein.

```bash
git clone https://github.com/NilsPvR/Gleitzeitkonto-Browser/
cd Gleitzeitkonto-Browser

# npm packages installieren
npm install
```
In `src/extension/contentscript/url.json` muss nun der Hauptteil der URL zum internen Fiori gespeichert werden: `"https://abc.cdef.domain.com:1234"`

```bash
# build the browser extension in /compressed
npm run publish
```