# Pacchetti dell'installatore Objlab

Questo repository contiene i pacchetti grandi che l'installatore di **Objlab Modernizzazione** prende da Internet. Il codice della suite non è qui. Gli stessi pacchetti si possono portare su una chiavetta per un PC senza Internet:

```
swanalyzer pacchetti prepara E:\pacchetti      (su un PC collegato)
```

Poi nell'installatore si sceglie «prendili da questa cartella».

## Come si verificano

Ogni Release contiene `pacchetti.json`, l'elenco firmato da Objlab con una firma Ed25519. L'elenco riporta nome, dimensione e sha256 di ogni pacchetto.

L'installatore rifiuta:
- un elenco che non è firmato da Objlab;
- un file che non corrisponde all'elenco, sia scaricato sia preso da una chiavetta.

## Contenuto della Release `pacchetti-2026.12`

| File | Cosa | Licenza |
|---|---|---|
| `objlab-postgresql-18.7-postgis-3.6.2.zip` | PostgreSQL 18.7 (binari ufficiali EnterpriseDB per Windows x64, firmati EnterpriseDB Corporation) con PostGIS 3.6.2 (bundle OSGeo). Esclusi pgAdmin, StackBuilder, documentazione e intestazioni | PostgreSQL License; PostGIS GPL v2; librerie con le loro licenze, elencate nel pacchetto |
| `postgis-3.6.2.tar.gz` | Sorgente di PostGIS 3.6.2, così come pubblicato da OSGeo | GPL v2 |
| `italia-z14.pmtiles` | Tessere vettoriali della mappa d'Italia fino allo zoom 14, estratte da una build Protomaps | Dati © OpenStreetMap contributors (ODbL); schema Protomaps Basemaps |
| `pacchetti.json` | L'elenco firmato | — |

Origini dei file:
- PostgreSQL: https://get.enterprisedb.com/postgresql/postgresql-18.7-4-windows-x64-binaries.zip
- PostGIS: https://download.osgeo.org/postgis/windows/pg18/archive/postgis-bundle-pg18-3.6.2x64.zip
- Sorgente PostGIS: https://download.osgeo.org/postgis/source/postgis-3.6.2.tar.gz
- Tessere: https://build.protomaps.com/

Objlab S.r.l. — https://www.objlab.it
