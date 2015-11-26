`o2Engine\Sources\Assets\FolderAsset.h`

# Класс FolderAsset

Наследуется от `Asset`.
Предназначен для работы с ассетами-папками. Содержит в себе список файлов внутри папки, на которую ссылается.

## Properties

`Getter<Ptr<MetaInfo>> meta;`

Мета информация.

***

`Getter<AssetInfosVec> insideAssets;`

Ассеты внутри папки, на которую ссылается ассет.

***

### Методы

`FolderAsset();`

Конструктор по умолчанию. Не загружает ничего, генерирует новый идентификатор ассета.

***

`FolderAsset(const String& path);`

Конструктор, загружающий ассет по заданному пути.

***

`FolderAsset(AssetId id);`

Конструктор, загружающий ассет по идентификатору.

***

`FolderAsset(const FolderAsset& asset);`

Конструктор копирования. Копирует все данные, генерирует новый идентификатор.

***

`~FolderAsset();`

Деструктор.

***

`FolderAsset& operator=(const FolderAsset& asset);`

Оператор копирования данных. Копирует список ассетов.

***

`AssetInfosVec GetContainingAssetsInfos() const;`

Возвращает массив информаций ассетов внутри папки, на которую ссылается.

***

`Ptr<MetaInfo> GetMeta() const;`

Возвращает мета-данные

***

### Приватные поля

`AssetInfosVec mContainingAssetsInfos`

Массив информации ассетов внутри папки, на которую ссылается этот ассет.

### Приватные методы

`void LoadData(const String& path)`

Загружает массив информации ассетов внутри папки, на которую ссылается этот ассет.



