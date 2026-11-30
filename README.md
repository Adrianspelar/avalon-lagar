# Avalons Lagar

Officiell lagstiftningssamling för staten Avalon.

En modern, mörk webbplats med alla grundlagar och lagar.

## Live på GitHub Pages

1. Skapa ett nytt repository på GitHub (t.ex. `avalon-lagar`)
2. Ladda upp innehållet i den här mappen till repots **root** (eller till `/docs`)
3. Gå till **Settings → Pages**
4. Under **Source** välj:
   - Branch: `main` (eller `master`)
   - Folder: `/ (root)`   ← eller `/docs` om du lagt filerna där
5. Spara. Efter någon minut får du en adress i stil med:

   `https://DITT-ANVANDARNAMN.github.io/avalon-lagar/`

### Alternativ: GitHub CLI

```bash
# I mappen avalon-lagar
git init
git add .
git commit -m "Avalons lagar – hemsida"
gh repo create avalon-lagar --public --source=. --remote=origin --push
# Aktivera sedan Pages i Settings → Pages
```

## Lokalt

Öppna bara `index.html` i webbläsaren – allt är inbäddat och fungerar offline.

## Innehåll

- **Regeringsformen** och **Yttrandefrihetsgrundlagen** (grundlagar)
- 16 övriga lagar (Brottsbalken, Polislagen, Trafiklagen m.fl.)
- Sök + filter
- Sidopanel med full lagtext

## Struktur

```
├── index.html      # Huvudsida
├── laws-data.js    # Alla lagtexter (inbäddade)
├── laws/           # Original .txt-filer
├── .nojekyll       # Gör att GitHub Pages inte kör Jekyll
└── README.md
```
