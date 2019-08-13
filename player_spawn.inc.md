Спавн игрока

Константы
---
* **MAX_AIR_OBJECTS** — количество объектов самолета
* **Float:SPAWN_DISTANCE_AREA** — радиус зоны
* **Float:AIR_DISTANCE** — дистанция полета
* **Float:AIR_FLIGHT** — высота полета
* **Float:AIR_SPEED** — скорость полета

Константы spawn_info
---
* **Float:spawn_pos_x** — начальная позиция x
* **Float:spawn_pos_y** — начальная позиция y
* **Float:spawn_f_pos_x** — конечная позиция x
* **Float:spawn_f_pos_y** — конечная позиция y
* **Float:spawn_angle** — угол

Переменные
---
* **SpawnInfo[MAX_PLAYERS][spawn_info]** — информация о начальной и конечной точке
* **bool:spawn_player[MAX_PLAYERS char]** — этап спавна
* **spawn_objects[MAX_PLAYERS][MAX_AIR_OBJECTS]** — объекты игрока
* **spawn_area[MAX_PLAYERS]** — зона автоспавна

Функции
---
> ```Создать начальную и финальную точку полета```
> ```pawn
> CreateSpawnInfo(playerid);
> ```
> * **playerid** — ID игрока

> ```Сгенерировать начальную и финальную точку полета```
> ```pawn
> GetDirectionOfAircraft(&Float:angle, &Float:x, &Float:y, &Float:fpoint_x, &Float:fpoint_y, Float:fault = 0.0);
> ```
> * **&Float:angle** — угол
> * **&Float:x** — начальная позиция x
> * **&Float:y** — начальная позиция y
> * **&Float:fpoint_x** — конечная позиция x
> * **&Float:fpoint_y** — конечная позиция y

