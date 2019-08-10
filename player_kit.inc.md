Система аптечек

Константы
---
* **KIT_AUTO_SAVE** — автосохранение
* **Float:KIT_HEALTH** — количество здоровья на одну аптечку
* **KIT_TIMER_ANIM** — продолжительность анимации лечения

Переменные
---
* **kit_timer[MAX_PLAYERS]** — таймер игрока

Функции
---
> ```Прикрепить аптечку к руке```
> ```pawn
> AttachKitToHand(%0);
> ```
> * **%0** — ID игрока

> ```Использовать аптечку```
> ```pawn
> PlayerKit(playerid);
> ```
> * **playerid** — ID игрока

> ```Прикрепить аптечку к рюкзаку```
> ```pawn
> AttachKitToPlayer(playerid);
> ```
> * **playerid** — ID игрока