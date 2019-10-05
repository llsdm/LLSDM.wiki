Изначально у игрока только карманы **NO_BACKPACK** размера. Рюкзак 1 уровня увеличивает инвентарь до **BACKPACK_LVL_SIZE** размера. За убийства и другие задания игрок получает опыт, который можно тратить на улучшение рюкзака. Один уровень стоит **BACKPACK_LVL_PRICE** умноженное на уровень рюкзака и добавляет **BACKPACK_LVL_SIZE** места.

Оружие будет автоматические перезаряжаться, если в инвентаре есть от него патроны. Это действие выполняется в паблике _OnPlayerWeaponShot_. Эту возможность можно отключить константой **BACKPACK_AUTO_RECHARGE**.

Константы
---
* **NO_BACKPACK** — размер карманов
* **BACKPACK_LVL_SIZE** — размер одного уровня
* **BACKPACK_LVL_PRICE** — цена одного уровня
* **BACKPACK_KIT_SIZE** — размер аптечки
* **BACKPACK_AMMO_SIZE** — размер патрона
* **BACKPACK_MIN_INDEX** — минимальный индекс инвентаря
* **BACKPACK_DIFFERENCE_IN_INDEX** — максимальный  индекс инвентаря
* **BACKPACK_AUTO_RECHARGE** — автоперезарядка оружия
* **BACKPACK_AUTO_SAVE** — автосохранение инвентаря

Функции
---
> ```Добавить предмет в слот инвентаря```
> ```pawn
> GivePlayerSubject(playerid, index, num);
> ```
> * **playerid** — ID игрока
> * **index** — ID слота
> * **num** — количество предметов

> ```Добавить предмет в слот инвентаря по определенному индексу```
> ```pawn
> GivePlayerSubjectIndex(playerid, index, num);
> ```
> * **playerid** — ID игрока
> * **index** — ID слота
> * **num** — количество предметов

> ```Замена оружия в инвентаре или транспорте```
> ```pawn
> PickUpPlayerAmmo(playerid, weaponid, ammo, bool:clear_ammo = true);
> ```
> * **playerid** — ID игрока
> * **weaponid** — ID оружия
> * **ammo** — количество патронов
> * **bool:clear_ammo** — очистка pAmmo

> ```Смена основного оружия```
> ```pawn
> ReplacePlayerWeapon(playerid, bool:show_backpack = false);
> ```
> * **playerid** — ID игрока
> * **bool:show_backpack** — открытие инвентаря

> ```Удаление слота без предметов```
> ```pawn
> CheckBackpackIndex(playerid, index = BACKPACK_MIN_INDEX);
> ```
> * **playerid** — ID игрока
> * **index** — ID слота

> ```Поиск количества предметов в слоте```
> ```pawn
> GetPlayerSubject(playerid, index, &index_i = 0);
> ```
> * **playerid** — ID игрока
> * **index** — ID слота
> * **&index_i** — получить id слота

> ```Размер инвентаря```
> ```pawn
> GetBackpackSize(playerid);
> ```
> * **playerid** — ID игрока

> ```Открыть инвентарь```
> ```pawn
> OpenBackpack(playerid);
> ```
> * **playerid** — ID игрока

> ```Выдать игроку аптечки```
> ```pawn
> GivePlayerKits(playerid, num);
> ```
> * **playerid** — ID игрока
> * **num** — количество

> ```Узнать количество аптечек у игрока```
> ```pawn
> GetPlayerKits(playerid);
> ```
> * **playerid** — ID игрока

> ```Выдать игроку карточки опыта оружия```
> ```pawn
> GiveWeaponExpCards(playerid, num);
> ```
> * **playerid** — ID игрока
> * **num** — количество

> ```Выдать игроку карточки опыта оружия PRO```
> ```pawn
> GiveWeaponExpCardsPro(playerid, num);
> ```
> * **playerid** — ID игрока
> * **num** — количество