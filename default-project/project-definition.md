# Projekt-definíció

A projekt három fő mappára tagolódik. Minden fájl célja és tárolási helye itt van meghatározva.

## Mappák

### Templates/
Az AI viselkedési sablonjai. Egy-egy fájl egy-egy üzemmódot ír le (counselaid, titkár, fordító stb.). Beszélgetés indításakor sablon választandó.

### Meetings/
Lezajlott beszélgetések tárolása.

Útvonal-séma:
```
Meetings/YYYYMMDD-HHmmSS_TemplateName/
  history.md
  summary.md
```

- `YYYYMMDD-HHmmSS` — a beszélgetés kezdetének időpontja (helyi idő, év-hónap-nap-óra-perc-mp).
- `TemplateName` — a használt sablon (Templates/ alóli) fájlneve kiterjesztés nélkül.
- `history.md` — a beszélgetés teljes átirata, időbélyegekkel.
- `summary.md` — rövid összefoglaló (legfontosabb döntések, feladatok, megfigyelések).

### Documents/
Egyéb projekt-szintű dokumentumok (kutatási anyagok, referenciák, kézi jegyzetek).

## Gyökérben
- `project-definition.md` — ez a fájl. A projekt struktúrája.
- `catalog.md` — a projekt minden fájljáról 1-2 mondatos tartalmi összefoglaló.
