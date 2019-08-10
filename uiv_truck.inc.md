Грузовики и патроны

[uiv.inc](/llsdm/LLSDM/blob/master/uiv/uiv.inc) — система транспорта **[[?]](/llsdm/LLSDM/wiki/uiv.inc)**

Константы enum
---
* **UIV_TRUCK_DIALOG_AMMO_ID** — диалог с выбором патронов
* **UIV_TRUCK_DIALOG_AMMO_NUM_ID** — диалог с количеством патронов

Переменные
---
* **truck_listitem[MAX_PLAYERS char]** — ID пункта в диалоге

Функции
---
> ```Открыть грузовик```
> ```pawn
> GiveAmmo(playerid, vehicleid);
> ```
> * **playerid** — ID игрока
> * **vehicleid** — ID транспорта

> ```Взять патроны с грузовика```
> ```pawn
> TakeAmmo(playerid, vehicleid, listitem, num);
> ```
> * **playerid** — ID игрока
> * **vehicleid** — ID транспорта
> * **listitem** — ID списка
> * **num** — количество патронов


