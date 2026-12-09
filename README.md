# edshop-web-assets

Veřejné soubory (CSS, případně JS) pro stránky eD SHOPu, servírované přes [jsDelivr](https://www.jsdelivr.com/). Záložní cesta pro případ, že CSS šablony nepůjde nahrát na server eD SHOPu. Zdrojový projekt šablony je v soukromém repu `edshop-web-pages`.

Repo je veřejné. Patří sem jen to, co si prohlížeč stejně stáhne.

## Adresa souboru

```
https://cdn.jsdelivr.net/gh/edsystemcz/edshop-web-assets@<verze>/<cesta>
```

- `@1`: nejnovější tag `v1.x.x`. Tuto verzi používají stránky v Esycu.
- `@v1.2.0` nebo SHA commitu: konkrétní neměnná verze.
- `@main`: poslední commit, jen na zkoušení (cache CDN až 12 hodin).
- `soubor.min.css` místo `soubor.css`: jsDelivr soubor sám minifikuje.

## Vydání nové verze

1. Commit a push do `main`.
2. Tag podle rozsahu změny: oprava a doplnění `v1.0.1`, `v1.1.0`; změna, která rozbije stávající stránky, `v2.0.0` (a stránky se přepnou na `@2`).
3. Pro rychlé projevení otevřít stejnou adresu přes `https://purge.jsdelivr.net/gh/edsystemcz/edshop-web-assets@1/<cesta>`.

Repo ani účet nepřejmenovávat, jméno je součástí adresy na každé stránce.

## Obsah

- `test/`: test načítání přes jsDelivr (`link.css` pro `<link>`, `import.css` pro `@import`).
