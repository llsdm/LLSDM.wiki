Изначально у игрока только карманы **NO_BACKPACK** размера. Рюкзак 1 уровня увеличивает инвентарь до **BACKPACK_LVL_SIZE** размера. За убийства и другие задания игрок получает опыт, который можно тратить на улучшение рюкзака. Один уровень стоит **BACKPACK_LVL_PRICE** умноженное на уровень рюкзака и добавляет **BACKPACK_LVL_SIZE** места.

Оружие будет автоматические перезаряжаться, если в инвентаре есть от него патроны. Это действие выполняется в паблике _OnPlayerWeaponShot_. Эту возможность можно отключить константой **BACKPACK_AUTO_RECHARGE**.

---

* **NO_BACKPACK** — Размер карманов
* **BACKPACK_LVL_SIZE** — Размер одного уровня
* **BACKPACK_LVL_PRICE** — Цена одного уровня
* **BACKPACK_KIT_SIZE** — Размер аптечки
* **BACKPACK_AMMO_SIZE** — Размер патрона
* **BACKPACK_MIN_INDEX** — Минимальный индекс инвентаря
* **BACKPACK_DIFFERENCE_IN_INDEX** — Максимальный  индекс инвентаря
* **BACKPACK_AUTO_RECHARGE** — Автоперезарядка оружия
* **BACKPACK_AUTO_SAVE** — Автосохранение инвентаря

---

> ```Добавить предмет в слот инвентаря```
> ```pawn
> GivePlayerSubject(playerid, index, num);
> ```
> * **playerid** — id игрока
> * **index** — id слота
> * **num** — количество предметов


> ```Добавить предмет в слот инвентаря по определенному индексу```
> ```pawn
> GivePlayerSubjectIndex(playerid, index, num);
> ```
> * **playerid** — id игрока
> * **index** — id слота
> * **num** — количество предметов

> ```Замена оружия в инвентаре или транспорте```
> ```pawn
> PickUpPlayerAmmo(playerid, weaponid, ammo, bool:clear_ammo = true);
> ```
> * **playerid** — id игрока
> * **weaponid** — id оружия
> * **ammo** — количество патронов
> * **bool:clear_ammo** — очистка pAmmo

> ```Смена основного оружия```
> ```pawn
> ReplacePlayerWeapon(playerid, bool:show_backpack = false);
> ```
> * **playerid** — id игрока
> * **bool:show_backpack** — открытие инвентаря

> ```Удаление слота без предметов```
> ```pawn
> CheckBackpackIndex(playerid, index = BACKPACK_MIN_INDEX);
> ```
> * **playerid** — id игрока
> * **index** — id слота

> ```Поиск количества предметов в слоте```
> ```pawn
> GetPlayerSubject(playerid, index, &index_i = 0);
> ```
> * **playerid** — id игрока
> * **index** — id слота
> * **&index_i** — получить id слота

> ```Размер инвентаря```
> ```pawn
> GetBackpackSize(playerid);
> ```
> * **playerid** — id игрока

> ```Открыть инвентарь```
> ```pawn
> OpenBackpack(playerid);
> ```
> * **playerid** — id игрока