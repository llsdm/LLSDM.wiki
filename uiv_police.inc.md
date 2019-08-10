Полицейский транспорт, оружие и рюкзаки

Константы
---
* **WEAPON_POLICE_AUTO_SAVE** — автосохранение

Константы enum
---
* **POLICE_DIALOGID_WEAPON** — диалог с информацией
* **POLICE_DIALOGID_SECOND_WEAPON** —  диалог с заменой оружия на запасное
* **POLICE_DIALOGID_TRUNK** — диалог о повторном оружии
* **POLICE_DIALOGID_VAN** — диалог со списком оружия и рюкзаков в фургонах

Переменные
---
* **weapon_id[MAX_PLAYERS char]** — ID оружия
* **weapon_old_id[MAX_PLAYERS char]** — ID старого оружия
* **weapon_old_ammo[MAX_PLAYERS]** — количество патронов в старом оружии
* **weapon_listitem[MAX_PLAYERS char]** — ID пункта в диалоге
* **weapon_type[MAX_PLAYERS char]** — тип (*дополнительное/основное*)
* **weapon_second[MAX_PLAYERS char]** — ID запасного оружия
* **bool:weapon_pick[MAX_PLAYERS char]** — добавлять или заменять оружие
* **bool:weapon_backpack[MAX_PLAYERS char]** — проверка на рюкзак