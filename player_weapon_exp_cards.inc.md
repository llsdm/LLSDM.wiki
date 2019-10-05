Карты опыта оружия

Константы
---
* **PLAYER_WEAPON_DIALOG_EXP_CARDS** — ID диалога
* **PLAYER_WEAPON_DIALOG_EXP_WARN** — ID диалога с ошибкой
* **PLAYER_WEAPON_EXP_CARD_SIMPLE** — минимальный опыт
* **PLAYER_WEAPON_EXP_CARD_PRO** — максимальный опыт

Переменные
---
* **player_weapon_exp_cardid[MAX_PLAYERS char]** — индекс карточки

Функции
---
> ```Активировать карту```
> ```pawn
> ApplyWeaponExpCard(playerid, cardid);
> ```
> * **playerid** — ID игрока
> * **cardid** — ID карты