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

Nun muss noch die URL für die Gleitzeitkonto-Website gespeichert werden. Hierzu in `./Webserver/url.json` die URL im Format `"https://abc.cdef.domain.com:1234/bla/bla/bla#btccatstime-display"` speichern. Diese Datei ebenfalls unter `./Extension` speichern.

Mit dem Ausführen des NPM-Scripts 'publishProject' sollte der Webserver und die Erweiterungen unter `./compressed` generiert werden. 