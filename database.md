Хранение всех данных игрока в базе данных.

+ database.inc — настройка подключения к базе данных
  + ../player/**database**/db_connect.inc — подключение к таблице аккаунтов
  + ../player/**database**/db_ban.inc — проверка на бан аккаунта
  + ../player/**database**/db_create.inc — создание аккаунта
  + ../player/**database**/db_skin.inc — выбор скина
  + ../player/**database**/db_dialogs.inc — диалоги авторизации/регистрации
  + ../player/**database**/db_upload.inc — загрузка данных
  + ../player/**database**/db_save.inc — сохранение данных
  + ../player/**database**/db_disconnect.inc — изменения на сервере после выхода
  + ../player/**database**/db_remove.inc — очистка переменных игрока

Структура accaunts
---
* pID — 
* pName — 
* pSkin — 
* pLife — 
* pPosition — 
* pExp — 
* pExpLife — 
* pMoney — 
* pKills — 
* pTimeKill — 
* pKillsLife — 
* pDeaths — 
* pWeapons — 
* pSecondWeapon — 
* pAmmo — 
* pBackpackLvl — 
* pBackpackSize — 
* pBackpackIndex — 
* pBackpackNumber — 
* pEmail — 
* pPassword — 
* pAdmin — 