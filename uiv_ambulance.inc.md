Кареты скорой помощи

[uiv.inc](/llsdm/LLSDM/blob/master/uiv/uiv.inc) — система транспорта **[[?]](/llsdm/LLSDM/wiki/uiv.inc)**

Константы unem
---
* **AMBULANCE_DIALOG_D1** — диалог с количеством аптечек
* **AMBULANCE_DIALOG_D2** — диалог со взятием аптечек

Функции
---
> ```Действие при нажатии [F]```
> ```pawn
> GiveKit(playerid, vehicleid);
> ```
> * **playerid** — ID игрока
> * **vehicleid** — ID транспорта

> ```Выдать аптечки игроку```
> ```pawn
> TakeKit(playerid, vehicleid, num)
> ```
> * **playerid** — ID игрока
> * **vehicleid** — ID транспорта
> * **num** — количество аптечек