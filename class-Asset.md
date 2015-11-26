`o2Engine\Sources\Assets\Asset.h`

# Asset

Класс `Asset` является базовым для всех классов ассетов. Содержит в себе мета-данные и расположения ассета. Предоставляет функционал по получению пути, идентификатора ассета и загрузку/сохранение ассета. В специализированных классах ассетов перегружен класс мета данных (`IMetaInfo`), функции сохранения и загрузки данных ассета (`LoadData` и `SaveData`) и функции сохранения мета-данных (`LoadMeta` и `SaveMeta`).

## Класс IMetaInfo

Содержит в себе идентификатор ассета, виртуальные функции получения типа ассета и проверки идентичности с другим объектом мета данных.

### Приватные поля

`AssetId mId`

Идентификатор ассета.

***

### Методы

`virtual Type::Id GetAssetType() const;`

Возвращает тип ассета, которому принадлежат мета данные.

***

`virtual bool IsEqual(Ptr<IMetaInfo> other) const;`

Проверяет эквивалентность другому объекту мета данных.

***

`AssetId ID() const;`

Возвращает идентификатор ассета.

***

## Класс Asset

### Properties

`Property<String> path;`

Путь расположения ассета относительно папки ассетов

***

`Getter<String> fullPath;`

Полный путь ассета относительно приложения.

***

`Getter<AssetId> id;`

Идентификатор ассета.

***

`Getter<Ptr<IMetaInfo>> meta;`

Мета-данные ассета.

***

### Методы

`Asset& operator=(const Asset& asset);`

Оператор копирования.

***

`AssetInfo GetAssetInfo() const;`

Возвращает информацию об ассете.

***

`String GetPath() const;`

Возвращает путь расположения ассета относительно папки ассетов.

***

`void SetPath(const String& path);`

Устанавливает новый путь расположения ассета относительно папки ассетов. Новый путь применяется только при сохранении ассета.

***

`String GetFullPath() const;`

Возвращает полный путь ассета относительно приложения.

***

`String GetDataFullPath() const;`

Возвращает полный путь собранного ассета относительно приложения.

***

`AssetId GetAssetId() const;`

Возвращает идентификатор ассета.

***

`Ptr<IMetaInfo> GetMeta() const;`

Возвращает мета-данные ассета.

***

`void Load();`

Загружает ассет. Использует текущий путь ассета.

***

`void Load(const String& path);`

Загружает ассет по заданному пути.

***

`void Load(AssetId id);`

Загружает ассет по идентификатору.

***

`void Load(const AssetInfo& info);`

Загружает ассет используя информацию о нем.

***

`void Save(const String& path, bool rebuildAssetsImmediately = true);`

Сохраняет ассет по заданному пути и пересобирает ассеты если `rebuildAssetsImmediately` равно `true`.

***

`void Save(bool rebuildAssetsImmediately = true);`

Сохраняет ассет по текущему пути и пересобирает ассеты если `rebuildAssetsImmediately` равно `true`.

***

`void Save(const AssetInfo& info, bool rebuildAssetsImmediately = true);`

Сохраняет ассет используя информацию и пересобирает ассеты если `rebuildAssetsImmediately` равно `true`.

***

`virtual const char* GetFileExtensions() const;`

Возвращает строку с перечисленными через пробел возможными расширениями файлов для данного типа ассета. Например для ассета изображения список расширений может быть таким: "png jpg bmp tiff".

***

