`o2Edngine/Sources/Assets/Assets.h`
***

# Система ассетов (Assets)

Класс `Assets` является синглтоном и обеспечивает работу с ассетами в проекте. Он позволяет создавать, загружать, удалять и перемещать отдельные ассеты. Так же позволяет получать папку ассетов, папку собранных ассетов, информацию об отдельном ассете, получать индекс ассета или его путь.

***
### Properties
`Getter<String> assetsPath;`

Возвращает директорию расположения ассетов.

***
### Функционал

`Assets()` 

Конструктор. Создает лог, сборщик ассетов, инициализирует типы ассетов, загружает дерево ассетов и собирает ассеты под платформу, если включена сборка при старте приложения.

***

`~Assets()` 

Деструктор. Уничтожает сборщик ассетов.

***

`String GetAssetsPath() const`

Возвращает расположение папки ассетов относительно папки приложения.

***
 
`String GetDataPath() const`

Возвращает расположение папки собранных ассетов относительно папки приложения.

***
 
`String GetAssetPath(AssetId id) const` 

Возвращает расположение ассета по его идентификатору относительно папки ассетов. Если ассет с таким идентификатором отсутствует, возвращается пустая строка.

***

`AssetId GetAssetId(const String& path) const` 

Возвращает идентификатор ассета по его расположению. Если такого ассета не существует, возвращается нулевой идентификатор.

***

`AssetInfo GetAssetInfo(AssetId id) const`

Возвращает информацию об ассете по его идентификатору. Если ассета с таким идентификатором не существует, возвращается пустая информация.

***
 
`AssetInfo GetAssetInfo(const String& path) const`

Возвращает информацию об ассете по его пути. Если такого ассета не существует, возвращается пустая информация.

***

`const TypesExtsDict GetAssetsExtensionsTypes() const`

Возвращает список типов ассетов соответствующих расширениям файлов.

***
 
`Ptr<Type> GetStdAssetType() const` 

Возвращает тип стандартного ассета - бинарный ассет.

***

`Ptr<Type> GetAssetTypeByExtension(const String& extension) const` 

Возвращает тип ассета по расширению файла. Если для такого расширения тип ассета не определен, возвращается тип стандартного ассета - бинарный ассет.

***

`template<typename _asset_type>
`Ptr<_asset_type> CreateAsset()`

Создает ассет определенного типа и возвращает указатель на него.

***
 
`template<typename _asset_type>
`Ptr<_asset_type> LoadAsset(const String& path)`

Загружает ассет по пути и возвращает указатель на него. Если ассета с таким расположением не существует, возвращается нулевой указатель.

***
 
`template<typename _asset_type>
`Ptr<_asset_type> LoadAsset(AssetId id)` 



***

`Ptr<Asset> LoadAsset(const AssetInfo& info)` 



***

`bool IsAssetExist(const String& path) const`



***
 
`bool IsAssetExist(AssetId id) const` 



***

`bool IsAssetExist(const AssetInfo& info) const`



***

`bool RemoveAsset(Ptr<Asset> asset, bool rebuildAssets = true)`



***
 
`bool RemoveAsset(const String& path, bool rebuildAssets = true)`



***
 
`bool RemoveAsset(AssetId id, bool rebuildAssets = true)`



***
 
`bool RemoveAsset(const AssetInfo& info, bool rebuildAssets = true)` 



***

`bool MoveAsset(Ptr<Asset> asset, const String& newPath, bool rebuildAssets = true)`



***
 
`bool MoveAsset(const String& path, const String& newPath, bool rebuildAssets = true)` 



***

`bool MoveAsset(AssetId id, const String& newPath, bool rebuildAssets = true)`



***
 
`bool MoveAsset(const AssetInfo& info, const String& newPath, bool rebuildAssets = true)`



***
 
`void RebuildAssets(bool forcible = false)` 



***

`static AssetId GetRandomAssetId()`
