# INGEN FILTER – download-side

Statisk hjemmeside, hvor man kan hente INGEN FILTER-appen til Android som APK-fil.

- `index.html` – forsiden med download-knap, spiloversigt, installationsguide og FAQ
- `privatliv.html` – privatlivspolitik (kan bruges som offentlig URL i App Store og Google Play)
- `assets/` – skrifttyper (Unbounded og DM Sans, SIL Open Font License), skærmbilleder og ikoner

## Hvor kommer APK-filen fra?

APK'en bygges automatisk af GitHub Actions i app-repoet `ZeliasDK/midnatkaos` ved hvert push til `main` og udgives som en
**Release** her i repoet. Download-knappen peger altid på den nyeste:

```
https://github.com/ZeliasDK/UdenFilter/releases/latest/download/INGEN-FILTER.apk
```

Siden viser selv versionsnummer, dato og filstørrelse fra den nyeste udgivelse.

## Hosting

GitHub Pages: Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
Siden ligger så på https://zeliasdk.github.io/UdenFilter/
