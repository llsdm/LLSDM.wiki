Система спецтранспорта

+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv.inc) — система транспорта
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_ambulance.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_ambulance.inc) — кареты скорой помощи и аптечки **[[?]](/llsdm/LLSDM/wiki/uiv_ambulance.inc)**
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_collector.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_collector.inc) — инкассаторские фургоны и сумки с деньгами **[[?]](/llsdm/LLSDM/wiki/uiv_collector.inc)**
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_police.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_police.inc) — полицейские машины и оружие **[[?]](/llsdm/LLSDM/wiki/uiv_police.inc)**
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_truck.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_truck.inc) — грузовики и патроны **[[?]](/llsdm/LLSDM/wiki/uiv_truck.inc)**
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_upload.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_upload.inc) — загрузка транспорта
+ ../**[uivehicles](/llsdm/LLSDM/tree/master/uivehicles)**/[uiv_editor.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_editor.inc) — редактор транспорта **[[?]](/llsdm/LLSDM/wiki/uiv_editor.inc)**


Константы
---
* **UIV_ANIMS** — анимация объектов [F]
  * **0** — отключить анимацию
  * **1** — анимация изменения размера объектов
  * **2** — анимация изменения цвета объектов
* **UIV_COLOR_WHITE** — основной цвет объектов
* **UIV_COLOR_YELLOW** — цвет объектов при взаимодействии
* **UIV_COLOR_GREY** — второй цвет для **UIV_ANIMS = 2**
* **UIV_TIMER_SPEED** — скорость анимации объектов
* **UIV_MAX_WEAPON_ID** — максимальный ID оружия для полицейской машины
* **UIV_MAX_KITS** — максимальное количество аптечек в карете скорой помощи
* **UIV_MAX_WEAPONS** — максимальное количества оружия в полицейском фургоне
* **UIV_MAX_BACKPACKS** — максимальное количество рюкзаков в полицейском фургоне
* **UIV_MAX_AMMO** — максимальное количество разновидностей патронов в грузовике
* **UIV_MAX_AMMO_IN_TRUCK** — максимальное количество патронов в одном пункте в грузовике
* **UIV_OPEN_DOORS** — блокировка дверей
* **UIV_MIN_EXP_WEAPON** — минимальный опыт оружия

ID моделей транспорта
---
* **AMBULANCE** — карета скорой помощи
* **COLLECTOR** — инкассаторский фургон
* **TRUCK** — военный грузовик
* **POLICE_VAN** — полицейский фургон
* **POLICE_LS** — патрульная машина LS
* **POLICE_SF** — патрульная машина SF
* **POLICE_LV** — патрульная машина LV
* **POLICE_JEEP** — полицейский джип

Константы enum
---
* **uiv_index** — индекс транспорта
* **uiv_object1** — первый объект []
* **uiv_object2** — второй объект F
* **uiv_size** — размер текста объекта
* **bool:uiv_anim** — анимация объектов
* **Float:uiv_dist** — дистанция для активации транспорта
* **bool:uiv_drop** — есть ли в транспорте лут
* **bool:uiv_loot** — блокирует транспорт, если его уже лутают
* **uiv_time** — счетчик инкассаторского фургона
* **uiv_timer** — таймер инкассаторского фургона
* **bool:uiv_hack** — проверка на активацию инкассаторского фургона
* **bool:uiv_death** — умер ли игрок в момент активации  инкассаторского фургона
* **uiv_pickup** — пикап с сумкой с деньгами
* **uiv_kits** — аптечки
* **uiv_weapon** — оружие в патрульных машинах и в джипе
* **uiv_weapon_exp** — опыт оружия
* **uiv_weapons** — оружие в полицейском фургоне
* **uiv_weapons_exp** — опыт оружия
* **uiv_backpacks** — рюкзаки в полицейском фургоне
* **uiv_ammo** — патроны в грузовике
* **uiv_ammoID** — ID оружия к патронам

Переменные
---
* **uiv_vehicleid[MAX_PLAYERS]** — ID транспорта в котором лутается игрок
* **uiv[MAX_VEHICLES][uiv_info]** — информация транспорта

Структура vehicles
---
* **index** — индекс
* **status** — статус *(пока не используется)*
* **group** — группа *(пока не используется)*
* **modelid** — ID модели
* **pos_x** — позиция x
* **pos_y** — позиция y
* **pos_z** — позиция z
* **angle** — угол

Функции
---
> ```Создать спецтранспорт```
> ```pawn
> CreateUIVehicle(modelid, Float:x, Float:y, Float:z, Float:a, color1 = -1, color2 = -1);
> ```
> * **modelid** — ID модели
> * **Float:x** — позиция x
> * **Float:y** — позиция y
> * **Float:z** — позиция z
> * **Float:a** — угол
> * **color1** — первый цвет
> * **color2** — второй цвет

> ```Установить лут в транспорт```
> ```pawn
> SetVehicleDrop(vehicleid, bool:update = false);
> ```
> * **vehicleid** — ID транспорта
> * **bool:update = false** — блокирует обновление инкассаторской машины

> ```Закрыть все диалоги и отключить лут транспорта```
> ```pawn
> ResettingVehicleDropForPlayer();
> ```

> ```Анимация объектов [F]```
> ```pawn
> ShowUIVehicle();
> ```

> ```Скрыть объекты [F]```
> ```pawn
> HideUIVehicle(vehicleid);
> ```
> * **vehicleid** — ID транспорта

> ```Открыть/закрыть задние двери или багажник транспорта```
> ```pawn
> TrunkOrRearDoorsOfVehicle(playerid, vehicleid = 0);
> ```
> * **playerid** — ID игрока
> * **vehicleid** — ID транспорта

> ```Найти транспорт перед игроком```
> ```pawn
> GetVehTrunk(vehicleid, &Float:x, &Float:y, &Float:z, Float:distance, &Float:angle);
> ```
> * **vehicleid** — ID транспорта
> * **&Float:x** — позиция x
> * **&Float:y** — позиция y
> * **&Float:z** — позиция z
> * **Float:angle** — дистанция
> * **&Float:angle** — угол
