# Polygon River — strona internetowa

Prosta, statyczna strona-wizytówka do wykorzystania jako "Website" w Google Play Console.

## Struktura
```
index.html      – strona główna
style.css       – style
assets/
  logo.svg      – logo (low-poly góry + rzeka), używane jako favicon i ikona hero
  icon-512.png  – PNG 512x512 (np. na potrzeby innych miejsc, social preview itp.)
  favicon-32.png
  favicon-192.png
```

## Hosting na GitHub Pages (krok po kroku)

1. Załóż nowe repozytorium na GitHub, np. `polygon-river-website` (może być publiczne).
2. Wgraj do niego całą zawartość tego folderu (`index.html`, `style.css`, `assets/`) — np.:
   ```bash
   git init
   git add .
   git commit -m "Polygon River website"
   git branch -M main
   git remote add origin https://github.com/<twoj-user>/polygon-river-website.git
   git push -u origin main
   ```
3. W repozytorium na GitHub wejdź w **Settings → Pages**.
4. W sekcji **Build and deployment** ustaw:
   - Source: `Deploy from a branch`
   - Branch: `main`, folder `/ (root)`
5. Zapisz. Po chwili (1–2 min) strona będzie dostępna pod adresem:
   ```
   https://<twoj-user>.github.io/polygon-river-website/
   ```
6. Ten adres wklej w Google Play Console jako link do strony ("Website").

## Edycja treści
- Tekst i sekcje: `index.html`
- Kolory / wygląd: `style.css` (zmienne w `:root`)
- Logo: `assets/logo.svg` — czysty SVG, łatwy do edycji w dowolnym edytorze wektorowym (np. Figma, Inkscape).
