Entities work as keys to find your Components.

## Create new Entity
To create entities you must first initialize your KeyIndex using:

`Entity.InitializeKeyIndex();`

When your KeyIndex is initialized you can create an Entity using:

`Entity foo = Entity.NewEntity()`