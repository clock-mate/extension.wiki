## Setup

Es wird [git](https://git-scm.org) benötigt, um das Repository zu klonen. [Node](https://nodejs.org) und NPM (oder bevorzugter andere Package Manager) müssen ebenfalls auf dem System installiert sein.

```bash
git clone https://github.com/NilsPvR/Gleitzeitkonto-Browser/
cd Gleitzeitkonto-Browser

# npm packages installieren
npm install
```
In `src/extension/contentscript/url.json` muss nun der Hauptteil der URL zum internen Fiori gespeichert werden: `"https://abc.cdef.domain.com:1234"`

```bash
# browser extension builden in /build
npm run build
```