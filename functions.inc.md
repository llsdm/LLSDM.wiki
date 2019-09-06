> ```Рандомное число с плавающей точкой```
> ```pawn
> floatrandom(%0);
> ```
> * **%0** — число

> ```Закрыть диалог```
> ```pawn
> ClosePlayerDialog(%0);
> ```
> * **%0** — ID игрока

> ```Скрыть игрока на радаре```
> ```pawn
> InvisiblePlayerIcon(%0);
> ```
> * **%0** — ID игрока

> ```Кикнуть игрока (фикс)```
> ```pawn
> PlayerKick(%0);
> ```
> * **%0** — ID игрока
---
> ```Определение нажатия клавиши игрока (фикс)```
> ```pawn
> HOLDING(%0)
> ```
> * **%0** — ID клавиши

---
> ```Диалог с предупреждением```
> ```pawn
> ShowPlayerReminder(playerid, const reminder[], dialogid = 0);
> ```
> * **playerid** — ID игрока
> * **const reminder[]** — текст предупреждения
> * **dialogid** — ID диалога

> ```Вектора```
> ```pawn
> GetVector(&Float:x, &Float:y, Float:angle);
> ```
> * **Float:x** — позиция x
> * **Float:y** — позиция y
> * **Float:angle** — угол