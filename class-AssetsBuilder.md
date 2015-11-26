`o2Engine/Sources/Assets/Builder/AssetsBuilder.h`

# Сборщик ассетов AssetsBuilder

Единственная задача сборщика ассетов - конвертация ассетов под целевую платформу. Конвертируются только те ассеты, которые были изменены. Конвертация происходит через специальные конверторы, предназначенные для определенных типов ассетов.

Этапы работы сборщика ассетов:

1. Очистка папки собранных ассетов при необходимости. 
* Проверяется базовый атлас - если в корневой директории ассетов отсутствует атлас ассет с именем `basicAtla.atlas`, он создается. 
* Поиск и создание мета-файлов к ассетам. 
* Построение деревьев ассетов для папки ассетов и папки собранных ассетов. 
* Поиск и конвертирование измененных или перемещенных ассетов
* Удаление ассетов
* Конвертирование новых ассетов
* Запуск пост-конвертации ассетов

Сборка ассетов вызывается функцией 

`void BuildAssets(const String& assetsPath, const String& dataAssetsPath, bool forcible = false)`

где `assetsPath` - папка ассетов, `dataAssetsPath` - папка собранных ассетов, `forcible` - необходимость полной пересборки ассетов.

### Приватные поля
`Ptr<LogStream> mLog;`

Поток лога для вывода ошибок и предупреждений во время сборки.

***

`String mSourceAssetsPath; `

Папка исходных ассетов.

***

`AssetTree mSourceAssetsTree; `

Дерево исходных ассетов.

***

`String mBuildedAssetsPath;`

папка собранных ассетов.

***

`AssetTree mBuildedAssetsTree;`

Дерево собранных ассетов.

***

`AssetTree::AssetsVec mModifiedAssets;`

Список измененных ассетов.

***

`ConvertersDict mAssetConverters;`

Список конверторов ассетов.

***

`StdAssetConverter mStdAssetConverter;`

Стандартный конвертор ассетов.

***

### Приватные методы

`void InitializeConverters();`

Инициализация конверторов ассетов.

***

`void RemoveBuildedAssets();`

Удаление всех собранных ассетов.

***

`void CheckBasicAtlas();`

Проверка наличия базового атласа: папка ассетов должна содержать ассет `BasicAtlas.atlas`.

***

`void CreateMissingMetas();`

Создает мета-файлы к ассетам, к которым они еще не созданы.

***

`void ProcessRemovedAssets();`

Производит удаление ассетов из папки собранных ассетов.

***

`void ProcessModifiedAssets();`

Конвертация измененных или перемещенных ассетов.

***

`void ProcessNewAssets();`

Конвертация новых ассетов.

***

`void ConvertersPostProcess();`

Пост конвертация ассетов.

***

`void ProcessMissingMetasCreation(FolderInfo& folder);`

Создает мета-файлы к ассетам в папке и подпапках.

***

`void GenerateMeta(Ptr<Type> assetType, const String& metaFullPath);`

Создает мета-файл для ассета.

***

`Ptr<IAssetConverter> GetAssetConverter(Type::Id assetTypeId);`

Возвращает указатель на конвертор ассетов для определенного типа ассета.

***

`void Reset();`

Сбрасывает параметры сборщика: пути, деревья ассетов и список измененных ассетов
