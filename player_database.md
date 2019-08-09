Хранение всех данных игрока в базе данных.

+ [database.inc](/llsdm/LLSDM/blob/master/database.inc) — настройка подключения к базе данных
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_connect.inc](/llsdm/LLSDM/tree/master/player/database/db_connect.inc) — подключение к таблице аккаунтов
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_ban.inc](/llsdm/LLSDM/tree/master/player/database/db_ban.inc) — проверка на бан аккаунта
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_create.inc](/llsdm/LLSDM/tree/master/player/database/db_create.inc) — создание аккаунта
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_skin.inc](/llsdm/LLSDM/tree/master/player/database/db_skin.inc) — выбор скина
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_dialogs.inc](/llsdm/LLSDM/tree/master/player/database/db_dialogs.inc) — диалоги авторизации/регистрации
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_upload.inc](/llsdm/LLSDM/tree/master/player/database/db_upload.inc) — загрузка данных
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_save.inc](/llsdm/LLSDM/tree/master/player/database/db_save.inc) — сохранение данных — сохранение данных
  + ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_remove.inc](/llsdm/LLSDM/tree/master/player/database/db_remove.inc) — очистка переменных игрока

---
Структура accaunts
---
* **pID** — индекс в таблице
* **pName** — имя игрока
* **pSkin** — ID скина
* **pLife** — живой ли игрок
* **pPosition** — позиция игрока
* **pExp** — опыт за все жизни
* **pExpLif**e — опыт за нынешнюю жизнь
* **pMoney** — деньги за нынешнюю жизнь
* **pKills** — общее количество убийств
* **pTimeKill** — время последнего убийства
* **pKillsLife** — количество убийств за нынешнюю жизнь
* **pDeaths** — количество смертей
* **pWeapons** — оружие
* **pSecondWeapon** — сделана ли замена оружия
* **pAmmo** — патроны
* **pBackpackLvl** — уровень инвентаря
* **pBackpackSize** — размер инвентаря
* **pBackpackIndex** — индексы предметов в инвентаре
* **pBackpackNumber** — количество предметов в слоте
* **pEmail** — адрес электронной почты
* **pPassword** — пароль
* **pAdmin** — уровень администратора

Структура ban-list
---
* **ID** — индекс в таблице
* **PlayerName** — имя нарушителя
* **AdminName** — имя администратора
* **Days** — количество дней
* **Message** — причина
* **DateOfBan** — дата бана
* **DateOfUnBan** — дата разбана
* **IP** — IP адрес
---
Алгоритм регистрации
---
1. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_connect.inc](/llsdm/LLSDM/tree/master/player/database/db_connect.inc) — подключение к таблице аккаунтов
2. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_dialogs.inc](/llsdm/LLSDM/tree/master/player/database/db_dialogs.inc) — диалоги авторизации/регистрации
3. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_skin.inc](/llsdm/LLSDM/tree/master/player/database/db_skin.inc) — выбор скина
4. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_create.inc](/llsdm/LLSDM/tree/master/player/database/db_create.inc) — создание аккаунта

Алгоритм авторизации
---
1. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_connect.inc](/llsdm/LLSDM/tree/master/player/database/db_connect.inc) — подключение к таблице аккаунтов
2. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_ban.inc](/llsdm/LLSDM/tree/master/player/database/db_ban.inc) — проверка на бан аккаунта
  1. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_remove.inc](/llsdm/LLSDM/tree/master/player/database/db_remove.inc) — очистка переменных игрока
3. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_dialogs.inc](/llsdm/LLSDM/tree/master/player/database/db_dialogs.inc) — диалоги авторизации/регистрации
4. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_upload.inc](/llsdm/LLSDM/tree/master/player/database/db_upload.inc) — загрузка данных

Алгоритм сохранения
---
1. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_save.inc](/llsdm/LLSDM/tree/master/player/database/db_save.inc) — сохранение данных — сохранение данных
2. ../[player](/llsdm/LLSDM/tree/master/player/)/**[database](/llsdm/LLSDM/tree/master/player/database)**/[db_remove.inc](/llsdm/LLSDM/tree/master/player/database/db_remove.inc) — очистка переменных игрока