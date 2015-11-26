`o2Engine/Sources/Assets/AssetsTree.h`

# Дерево ассетов (AssetsTree)

Класс `AssetsTree` содержит в себе дерево ассетов для какой-либо директории. Позволяет искать информацию об ассетах (`AssetInfo`) внутри себя.
Дерево ассетов строится из нодов `AssetNode`, которые соответствуют ассетам и могут в себе хранить информацию о вложенных ассетах, времени редактирования ассета.
Используется в системе ассетов, сборщике ассетов.

***
## Класс AssetsTree::AssetNode
Наследуется от [AssetInfo](https://github.com/zenkovich/o2/wiki/AssetInfo) и [ITreeNode]()

### Публичные поля

`Ptr<Asset::IMetaInfo> mMeta`

Мета-информация ассета.

***

`TimeStamp mTime`

Время последнего изменения ассета.

***

## Класс AssetsTree

### Публичные поля

`String mPath`

Путь, относительно которого построено дерево ассетов.

***

`Ptr<LogStream> mLog`

Указатель на поток лога, в который выводятся ошибки и предупреждения при построении дерева.

***

`AssetsVec mRootAssets`

Список ассетов в папке, относительно которой построено дерево.

***

`AssetsVec mAllAssets`

Список все ассетов в дереве.

***

### Методы

`void BuildTree(const String& path);`

Строит дерево ассетов для указанной директории.

***

`Ptr<AssetNode> FindAsset(const String& path) const;`

Ищет ассет с заданным расположением и возвращает его. Если такого ассета нет в дереве - возвращает null.

***

`Ptr<AssetNode> FindAsset(AssetId id) const;`

Ищет ассет с заданным идентификатором и возвращает его. Если такого ассета нет в дереве - возвращает null.

***

`AssetInfo FindAssetInfo(const String& path) const;`

Ищет ассет с заданным расположением и возвращает инофрмацию о нем. Если такого ассета не существет - возвращает пустую информацию.

***

`AssetInfo FindAssetInfo(AssetId id) const;`

Ищет ассет с заданным идентификатором и возвращает инофрмацию о нем. Если такого ассета не существет - возвращает пустую информацию.

***

`Ptr<AssetNode> AddAsset(Ptr<AssetNode> asset);`

Добавляет ассет в дерево, с учетом его расположения.

***

`void RemoveAsset(Ptr<AssetNode> asset, bool release = true);`

Удаляет ассет из дерева и уничтожает ноду при необходимости (`release`).

***
`void Clear();`

Очищает содержимое дерева.

***

### Приватные методы

`void LoadFolder(FolderInfo& folder, Ptr<AssetNode> parentAsset);`

Загружает информацию об ассетах в папке, рекурсивно запускается в подпапках.
***

`Ptr<AssetNode> LoadAsset(const String& path, Ptr<AssetNode> parent, const TimeStamp& time);`

Загружает информацию об ассете по заданному пути.
