> v0.3 beta
* gamemode: **[LLSDM.pwn](/llsdm/LLSDM/blob/master/LLSDM.pwn)**
* database: **[llsdm.sql](/llsdm/LLSDM/blob/master/llsdm.sql)**

+ **[admin](/llsdm/LLSDM/tree/master/admin)**
  + **[CMD](/llsdm/LLSDM/tree/master/admin/CMD)**
    + [cmd_disconnect.inc](/llsdm/LLSDM/blob/master/admin/CMD/cmd_disconnect.inc) — бан и кик игрока
    + [cmd_go.inc](/llsdm/LLSDM/blob/master/admin/CMD/cmd_go.inc) — телепорт к игроку или игрока к себе
    + [cmd_restart.inc](/llsdm/LLSDM/blob/master/admin/CMD/cmd_restart.inc) — рестарт сервера (используется gmx)
    + [cmd_say.inc](/llsdm/LLSDM/blob/master/admin/CMD/cmd_say.inc) — оповещания
  + [admin_click_map.inc](/llsdm/LLSDM/blob/master/admin/admin_click_map.inc) — телепорт по метке на карте
+ **[global](/llsdm/LLSDM/tree/master/global)**
  + **[maps](/llsdm/LLSDM/tree/master/global/maps)**
    + [lost_venturas.inc](/llsdm/LLSDM/blob/master/global/maps/lost_venturas.inc)
    + [remove_billboards.inc](/llsdm/LLSDM/blob/master/global/maps/remove_billboards.inc) — удаление билбордов и плакатов
  + [billboards.inc](/llsdm/LLSDM/blob/master/global/billboards.inc) — система билбордов **[[?]](/llsdm/LLSDM/wiki/billboards.inc)**
+ **[player](/llsdm/LLSDM/tree/master/player/)**
  + **[database](/llsdm/LLSDM/tree/master/player/database)** **[[?]](/llsdm/LLSDM/wiki/player_database)**
    + [db_ban.inc](/llsdm/LLSDM/tree/master/player/database/db_ban.inc) — проверка на бан аккаунта
    + [db_connect.inc](/llsdm/LLSDM/tree/master/player/database/db_connect.inc) — подключение к таблице аккаунтов
    + [db_create.inc](/llsdm/LLSDM/tree/master/player/database/db_create.inc) — создание аккаунта
    + [db_dialogs.inc](/llsdm/LLSDM/tree/master/player/database/db_dialogs.inc) — диалоги авторизации/регистрации
    + [db_remove.inc](/llsdm/LLSDM/tree/master/player/database/db_remove.inc) — очистка переменных игрока
    + [db_save.inc](/llsdm/LLSDM/tree/master/player/database/db_save.inc) — сохранение данных
    + [db_skin.inc](/llsdm/LLSDM/tree/master/player/database/db_skin.inc) — выбор скина
    + [db_upload.inc](/llsdm/LLSDM/tree/master/player/database/db_upload.inc) — загрузка данных
  + **[fixes](/llsdm/LLSDM/tree/master/player/fixes)**
    + [fix_loading_anims.inc](/llsdm/LLSDM/blob/master/player/fixes/fix_loading_anims.inc) — подгрузка анимаций
  + **[textdraws](/llsdm/LLSDM/tree/master/player/textdraws)**
    + [td_gamemode_version.inc](/llsdm/LLSDM/blob/master/player/textdraws/td_gamemode_version.inc) — версия мода
    + [td_hud.inc](/llsdm/LLSDM/blob/master/player/textdraws/td_hud.inc) — худ игрока
    + [td_map.inc](/llsdm/LLSDM/blob/master/player/textdraws/td_map.inc) — карта
  + [player_afk_checker.inc](/llsdm/LLSDM/blob/master/player/player_afk_checker.inc) — проверка игрока на AFK
  + [player_attach_weapon.inc](/llsdm/LLSDM/blob/master/player/player_attach_weapon.inc) — прикрепление оружия к игроку
  + [player_backpack.inc](/llsdm/LLSDM/blob/master/player/player_backpack.inc) — инвентарь **[[?]](/llsdm/LLSDM/wiki/player_backpack.inc)**
  + [player_kit.inc](/llsdm/LLSDM/blob/master/player/player_kit.inc) — система аптечек **[[?]](/llsdm/LLSDM/wiki/player_kit.inc)**
  + [player_leader.inc](/llsdm/LLSDM/blob/master/player/player_leader.inc) — поиск лидера **[[?]](/llsdm/LLSDM/wiki/player_leader.inc)**
  + [player_spawn.inc](/llsdm/LLSDM/blob/master/player/player_spawn.inc) — спавн игрока **[[?]](/llsdm/LLSDM/wiki/player_spawn.inc)**
  + [player_weapon_exp_cards.inc](/llsdm/LLSDM/blob/master/player/pplayer_weapon_exp_cards.inc) — карты опыта оружия **[[?]](/llsdm/LLSDM/wiki/player_weapon_exp_cards.inc)**
+ **[uiv](/llsdm/LLSDM/tree/master/uivehicles)**
  + [uiv.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv.inc) — система транспорта **[[?]](/llsdm/LLSDM/wiki/uiv.inc)**
  + [uiv_ambulance.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_ambulance.inc) — кареты скорой помощи и аптечки **[[?]](/llsdm/LLSDM/wiki/uiv_ambulance.inc)**
  + [uiv_collector.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_collector.inc) — инкассаторские фургоны и сумки с деньгами **[[?]](/llsdm/LLSDM/wiki/uiv_collector.inc)**
  + [uiv_police.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_police.inc) — полицейские машины и оружие **[[?]](/llsdm/LLSDM/wiki/uiv_police.inc)**
  + [uiv_truck.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_truck.inc) — грузовики и патроны **[[?]](/llsdm/LLSDM/wiki/uiv_truck.inc)**
  + [uiv_upload.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_upload.inc) — загрузка транспорта
  + [uiv_editor.inc](/llsdm/LLSDM/blob/master/uivehicles/uiv_editor.inc) — редактор транспорта **[[?]](/llsdm/LLSDM/wiki/uiv_editor.inc)**
- [color.inc](/llsdm/LLSDM/blob/master/colors.inc) — цвета
- [database.inc](/llsdm/LLSDM/blob/master/database.inc) — подключение к базе данных
- [functions.inc](/llsdm/LLSDM/blob/master/functions.inc) — глобальные функции **[[?]](/llsdm/LLSDM/wiki/functions.inc)**
- [info.inc](/llsdm/LLSDM/blob/master/info.inc) — данные игрока и сервера **[[?]](/llsdm/LLSDM/wiki/info.inc)**
- [library.inc](/llsdm/LLSDM/blob/master/library.inc) — библиотека
- [settings.inc](/llsdm/LLSDM/blob/master/settings.inc) — основные константы **[[?]](/llsdm/LLSDM/wiki/settings.inc)**