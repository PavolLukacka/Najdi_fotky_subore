# Nájdi fotky v súboroch

Malé konzolové nástroje v **C#** na prácu s fotkami v priečinkoch projektov.

| Súbor | Čo robí |
|---|---|
| `najdi_fotky.cs` | prejde priečinok aj podpriečinky, nájde obrázky (`jpg`, `png`, `bmp`, `gif`, `jpeg`, `tiff`) a skopíruje do cieľového priečinka tie, ktorých názov **neobsahuje** zakázané slová (napr. `audit`, `zmluva`, `layout`) |
| `kód_premenovanie_podľa_indexu.cs` | premenovanie súborov podľa poradia |
| `Vypis_všetkych_suborov_do_konzoly.cs` | výpis všetkých súborov priečinka do konzoly |

## Použitie

Zdrojový a cieľový priečinok a zoznam zakázaných slov sa nastavujú priamo v `najdi_fotky.cs`
(`sourcePath`, `targetPath`, `badWords`). Spustenie: nový konzolový projekt `dotnet new console`, vložiť súbor a `dotnet run`.
