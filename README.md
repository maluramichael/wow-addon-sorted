# wow-addon-sorted

<!-- links:start -->
[![Support me on Ko-fi](https://malura.de/assets/badge/kofi.svg)](https://malura.de/go/kofi?ref=wow-addon-sorted)
[![Check out my page](https://malura.de/assets/badge/malura.svg)](https://malura.de/go/site?ref=wow-addon-sorted)
[![Join the Discord](https://malura.de/assets/badge/discord.svg)](https://malura.de/go/discord?ref=wow-addon-sorted)
<!-- links:end -->

Meine Kopie des World-of-Warcraft-Addons **Sorted** von Daft Vader. Das Addon ersetzt die Standard-Taschen durch eine zusammengefasste Ansicht mit Kategorien, Suche und Filtern.

Ich habe es hier liegen, weil ich einen Lua-Fehler beheben musste, den ich beim Spielen bekommen habe. Der Code stammt bis auf diesen Fix nicht von mir.

## Was das Addon macht

- Alle Taschen als eine durchsuchbare Liste statt einzelner Beutel.
- Gegenstände werden in Kategorien einsortiert, die sich anpassen und mit eigenen Icons versehen lassen (`Category.lua`, `IconPicker.lua`, `MarkerIconMenu.lua`).
- Filtern und Sortieren nach Qualität, Typ, Gebunden-Status und ähnlichem (`Filtering.lua`, `Sorting.lua`).
- Eigene Ansichten für Bank, Kriegsmeuterei-Bank, Gildenbank und Leerenlager (`FrameBuilder_*.lua`).
- Ein Währungs-Tracker (`FrameBuilder_CurrencyTracker.lua`, `List_Currencies.lua`).
- Einstellungsprofile pro Charakter oder Account (`SettingsProfiles.lua`), Skinning für andere Oberflächen-Addons (`Skinning.lua`).
- Geöffnet wird die Konfiguration mit `/sorted`.

## Versionen

Es liegen mehrere TOC-Dateien bei, für Retail (`Sorted_Mainline.toc`), Mists of Pandaria Classic (`Sorted_Mists.toc`) und Classic Era (`Sorted_Vanilla.toc`).

## Meine Änderung

`S.GetData()` kann `nil` liefern, bevor die Charakterdaten initialisiert sind. `HasProfile` hat das nicht geprüft und ist beim Einloggen mit einem Fehler ausgestiegen. Ich habe den fehlenden Nil-Check ergänzt.

## Hinweis

Das ist kein eigenes Projekt und kein gepflegter Fork. Wer das Addon benutzen will, sollte die offizielle Version von Daft Vader nehmen, nicht diesen Stand hier.

Bugs, questions, ideas: come to the [Discord](https://malura.de/go/discord?ref=wow-addon-sorted).
