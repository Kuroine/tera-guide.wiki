## Debug mode commands
All debug messages are output to the TERA Toolbox (Tera-Proxy) console.

Toolbox(/8) | Command Description
--- | ---
guide&nbsp;debug&nbsp;hp | 	On off. displaying information about the health of the boss.
guide&nbsp;debug&nbsp;abnormal | On off. displaying information about the effects of the boss.
guide&nbsp;debug&nbsp;skill | On off. displaying information about the skills of the boss.
guide&nbsp;debug&nbsp;boss | On off. displaying information about the boss.
guide&nbsp;debug&nbsp;dm | On off. displaying Dungeon Message information.
guide&nbsp;debug&nbsp;qb | On off. Quest Balloon information display.
guide&nbsp;debug debug | On off. output**all** debug information (the above options are ignored).
guide&nbsp;debug&nbsp;chat | On off. outputting debug information to the Proxy chat in the game.
guide&nbsp;debug&nbsp;status | Display the status of all debug mode settings.

Note: the entered debug settings are not saved after exiting the game, to save the settings, edit the dbg.json file (the names of the keys in the file are similar to the commands in the debug mode).


## Event Handler Commands
Toolbox(/8) | Command Description
--- | ---
guide&nbsp;event&nbsp;load&nbsp;`zone` | Load the `zone` guide specified in the parameter (specifies the dungeon id from the list of supported). The **test** value can be specified for reading the guide from the guides / test.js file .
guide&nbsp;event&nbsp;reload | Reload the configuration of the currently loaded guide. In case of a critical error in the reloaded guide, it will be unloaded; after fixing the errors, you need to reload the guide with the guide event load command.
guide&nbsp;event&nbsp;trigger&nbsp;`key` | Execute an event from the loaded guide, where  `key` the event key is indicated.
guide&nbsp;event&nbsp;spawn&nbsp;`context` | Create an object (item, plate, etc.) that `context` specifies a JSON record.
guide&nbsp;event&nbsp;text&nbsp;`context` | Display a text message in a chat or on a screen where `context` the entry is specified in JSON format.

### Examples Of
    /8 guide event load 3026
    /8 guide event trigger "s-3026-1000-2153-0"
    /8 guide event text '{"sub_type":"message","message":"Сообщение"}'
    /8 guide event spawn '{"sub_type":"item","id":"88704","sub_delay":"999999"}'

## How to create your own guide
#### English version of this document here: https://github.com/tera-toolbox-mods/tera-guide (for obsolete version of module)

First, set the debug parameters in dbg.json (see the description of the parameters above), then enter the dungeon for which you want to create a guide. Once you are logged in, look in the console for the id. Next, create a file in the guides folder . The file name must consist of a dungeon id (number) with the extension ".js". The first line in the file must be a comment with the name of the dungeon in English (see examples in the existing files). No editing of the config.json file is required, all the necessary configuration information for the created guide will be added automatically when you enter the game.

It is important to note that you will need to include the basic download information in the generated file ( module.exports = {};).

When the module is loaded, you can intercept hooks using a key load. This key will be called with the submit argument passed after loading. Hooks will be automatically unloaded after the module finishes.

So now to create actions, enable the debug option and register the attacks / effects of the boss, and then script what needs to be done during these attacks. Refer to the options below (things you can summon when applying an effect or attack).

### Key Naming
The prefix indicates the agent to handle the effect. However, apart from that, there are subtypes for effects.

Subtype | Description
--- | ---
m | The effect was put on you by a mob. (m = mob)
e | The effect was imposed on you by "nobody" / the server. (e = empty)
b | The effect was applied to BAM. (b = bam)

The prefix `s` indicates the processing of the boss's skill.

The prefix `h` indicates the health of the boss. For the dungeon, "h-huntingZoneId-templateId-60" means it will work at 60% health.

The prefix `dm` indicates dungeon message processing.

The prefix `qb` indicates the quest balloon processing.

When creating an entry, use the prefix followed by "-huntingZoneId-templateId-" after the last "-", enter the effect ID, skill ID, or hp%.

### Options
Key| Required| Values| Usage
--- | --- | --- | ---
type | Yes | spawn, text, stop_timer, func | Determines what action(s) will be taken when the event is called
sub_type | Yes(text), Maybe(spawn), No | message(text), notification(text), alert(text), warning(text), collection(spawn(default)), item(spawn), build_object(spawn) | Used in conjunction with certain types.
id | Yes(spawn, sound, stop_timer), No | A unique identifier not used "anywhere" else in the file. | It's used for spawning item(the item id), stopping a notification/text in progress and id of a sound. **DO NOT USE 0 FOR THE ID IN ANY CASE!**
delay | No | A delay in milliseconds | Creates a timer that can be used to delay ANY event.
sub_delay | Да(spawn), Нет | Продолжительность существования в миллисекундах. | Используется при спавне объектов.
distance | Возможно(spawn), Нет | Дистанция в единицах (1 метр = 25 ед.) | Используется при спавне (насколько далеко будет размещено относительно босса).
offset | Возможно(spawn), Нет | [-PI, PI] | Используется при спавне (угол смещения относительно босса). **используйте это или pos**
pos | Возможно(spawn), Нет| {x, y, z} | Используется при спавне (указание координат на карте). **используйте это или offset**
message | Да(text), Нет | Текст, который вы хотите отобразить при выполнении записи. | Используйте с типом **text**.
func | Да(func), Нет | Функция, которая должна вызываться при выполнении записи. | Вызов будет передан указанной функции с параметрами события, из которого оно было вызвано, такими как: сущность обработчиков (handlers), сущность объекта босса (entity), сущность события (event) и сущности модуля (dispatch).
class_position | Нет | tank, dps, heal, priest, mystic, lancer | Если это используется, событие будет выполняться только для указанного игрового класса.

## Основные объекты маркеров
id | Название
-- | --
553 | Цилиндр с циазмами
912 | Яйцо страуса
445 | Эфра
537 | Мутировавший гриб
413 | Сладкий сеноцвет
476 | Лазурный осколок
548 | Отражающий корень

![](http://dev.hsdn.org/git/items.png)

## Объекты маркеров подсветки
id | Название | Свечение
-- | -- | --
89542 | Диск уничтожения | Синий столб
89543 | Диск уничтожения | Фиолетовый столб
206960 | Ящик с дыханием мира | Красный столб
110684 | Исключительное Парные клинки | Синий столб (без надписи)
88704 | Памятная монета Велики | Высокий столб

![](http://dev.hsdn.org/git/items_markers4.png?01)

## Список идентификаторов данжей
https://teralore.com/ru/instances/  
https://teralore.com/en/instances/