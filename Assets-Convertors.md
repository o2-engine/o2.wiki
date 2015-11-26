`o2Engine\Sources\Assets\Builder\IAssetsConvertor.h`
`o2Engine\Sources\Assets\Builder\StdAssetConverter.h`

# Конвертеры ассетов

Конвертеры нужны для конвертирования ассетов. Им назначаются типы ассетов, которые они конвертируют. Сборщик ассетов использует конвертеры при изменении, удалении или добавлении нового ассета. После конвертации ассет может иметь несколько фалов. Все конвертеры унаследованый от базового интерфейса `IAssetsConverter`. 

## Интерфейс конвертера ассетов IAssetsConverter

### Методы

`Vector<Type::Id> GetProcessingAssetsTypes() const;`

Возвращает типы ассетов, с которыми работает конвертер.

***

`void ConvertAsset(const AssetTree::AssetNode& node);`

Конвертирует ассет.

***

`void RemoveAsset(const AssetTree::AssetNode& node);`

Удаляет ассет.

***

`void MoveAsset(const AssetTree::AssetNode& nodeFrom, const AssetTree::AssetNode& nodeTo);`

Перемещает ассет.

***

`void AssetsPostProcess();`

Пост обработка ассетов.

***

`void Reset();`

Сброс параметров.

***

`void SetAssetsBuilder(Ptr<AssetsBuilder> builder);`

Устанавливает сборщик ассетов.

***

## Стандартный конвертер ассетов StdAssetConverter

Стандартный конвертер используется для тех ассетов, для которых не обозначен какой-либо другой конвертер. Работа заключается в простом копировании файла ассета.

## Конвертер папок FolderAssetConverter

Данный конвертер используется только для папок и его работа заключается в создании и удалении папок.

## Конвертер изображений ImageAssetConverter

Используется для изображений. Данный конвертер не производит никаких операций с изображениями, которые помещены в атлас.