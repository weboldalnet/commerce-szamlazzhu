## [1.0.0] - 2026-01-06
### Alap teszt - Commit #2

## [1.0.1] - 2026-01-06
### Fájlok feltöltésének tesztelése

## [1.0.6] - 2026-11-09
### Számlák lista: a befejezetlen „Log megtekintése (Hamarosan)” menüpont kivéve

## [1.0.7] - 2026-11-27
### Tételmegjegyzés a számlán
- A számlatétel adatai között opcionális `comment` is lehet; ha van, a Számlázz.hu tétel megjegyzésébe kerül
  (legfeljebb 255 karakter). A webshop ide teszi a soronkénti termékmezőket, pl. „Felirat a tortára: Boldog szülinapot!”.
  Visszafelé kompatibilis: `comment` nélkül a számla változatlan.
