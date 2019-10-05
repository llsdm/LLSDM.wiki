Константы player_info
---
* **pID** — индекс
* **pAdmin** — уровень админки
* **pName[MAX_PLAYER_NAME]** — имя 
* **pPassword[MAX_PLAYER_PASSWORD]** — пароль
* **pEmail[MAX_PLAYER_EMAIL]** — электронная почта
* **pSkin** — скин
* **pLife** — жизнь
* **Float:pHealth** — здоровье
* **Float:pLastDamage** — последний урон (*пока не используется*)
* **pExpLife** — опыт за жизнь
* **pExp** — опыт за все время
* **pMoney** — деньги за жизнь
* **pBagMoney** — деньги с сумки
* **pKills** — убийства
* **pTimeKill** — время последнего убийства
* **pKillsLife** — убийства за жизнь
* **pDeaths** — смерти
* **pWeapons[MAX_WEAPONS+1]** — оружие
* **pWeaponExp[MAX_WEAPONS+1]** — опыт оружия
* **pSecondWeapon** — сделана ли замена оружия
* **pAmmo[MAX_WEAPONS]** — патроны
* **pBag** — есть ли у игрока сумка
* **pBackpackLevel** — уровень рюкзака
* **pBackpackSize** — размер рюкзака

Константы server_info
---
* **sOnline** — количество игроков на сервере

Переменные
---
* **MAX_COLLECTOR_VEHICLES** — количество машин с сумками
* **bool:player_authorized[MAX_PLAYERS char]** — авторизация
* **pInfo[MAX_PLAYERS][player_info]** — информация об игроке
* **sInfo[server_info]** — информация о сервере
* **backpack_index[MAX_PLAYERS][LLSDM_MAX_BACKPACK_SLOTS]** — ID слотов
* **backpack_number[MAX_PLAYERS][LLSDM_MAX_BACKPACK_SLOTS]** — количество предметов в слоте

Директивы
---
* **PlayerConnect** — увеличивает число онлайна
* **PlayerDisconnect** — уменьшает
---
> ```Проверка на авторизацию```
> ```pawn
> IsPlayerAuthorized(%0);
> ```
> * **%0** — ID игрока