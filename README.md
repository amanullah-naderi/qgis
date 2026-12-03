# Gletscher-Island

Geodaten- und Kartenprojekt mit **QGIS** zur Untersuchung von Gletschern, Flächenveränderungen, Gewässern, Straßen sowie Vulkanen auf Island im Rahmen der Lehrveranstaltung **Geo-Informationssysteme (SoSe 2024)**.

> **Hinweis:** Das Projekt nutzt Geodaten- und GIS-Formate (QGIS, Shapefile, GeoPackage, XML) und enthält keine klassische Programmiersprache.

## Projektstruktur

```text
Gletscher-Island/
├── Bilder/                # Kartenexporte, Abbildungen oder Referenzen
└── QGIS-Gletscher/
    ├── geo.qgz            # QGIS-Projektdatei
    ├── *.shp / *.shx / *.dbf / *.prj / *.cpg  # ESRI Shapefiles (u. a. Gletscherflächen, Zentren, Straßen, Gewässer, Vulkane, Testdaten)
    ├── *.gpkg             # GeoPackage-Geodaten (u. a. Gletscherflächen, Differenzen, Routen/Gebiete)
    └── *.xml              # Metadaten-Datei (z. B. zu Island-Geodaten)
```

## Verwendung

1. **QGIS installieren** (z. B. QGIS LTR).
2. Die Projektdatei **`QGIS-Gletscher/geo.qgz`** in QGIS öffnen, um Ebenen, Stile und Analysen direkt einzusehen.
3. Alternativ lassen sich einzelne `.gpkg`- oder `.shp`-Dateien in QGIS oder anderen GIS-Werkzeugen laden.