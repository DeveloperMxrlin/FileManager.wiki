Player Data Instances are created for every Player at joining and deleted when players are quitting.

Player Datas have two important Maps:

* Data Map

* Changed Values Map

### Changed Values Map
... is used for every Value that is changed in the current File, this map always have to be cleaned when an Inventory is closed!

### Data Map
... is used for everything, like the information type, the save type....

Everything in the Data Map has a strict Key, that should be: `Prefix:ValueType` so for example: ```yaml:file```. The Prefix prevents that keys are used double.

Add something into the Data map by using `PlayerData#addData(String key, Object obj)` or remove Data by using `PlayerData#remKey(String key)`.
Get something from the Map with `PlayerData#getData(String key)`.