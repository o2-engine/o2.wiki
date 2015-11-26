`o2Engine\Sources\Assets\BinaryAsset.h`

# Бинарный файл BinaryAsset

Данный тип ассета предназначен для работы с файлами в бинарном формате. Позволяет получать данные, сохранять данные и получать их размер в байтах.

### Properties

`Getter<char*> data`

Данные ассета.

***

`Getter<UInt> dataSize`

Размер данных ассета в байтах.

***

`Getter<Ptr<MetaInfo>> meta`

Мета-данные ассета.

***

### Методы

`BinaryAsset();`

Конструктор ассета по умолчанию. Генерирует идентификатор. Не загружает никаких данных.

***

`BinaryAsset(const String& path);`

Конструктор с загрузкой ассета по пути.

***

`BinaryAsset(AssetId id);`

Конструктор с загрузкой ассета по идентификатору.

***

`BinaryAsset(const BinaryAsset& asset);`

Конструктор копирования. Генерирует идентификатор и копирует данные.

***

`~BinaryAsset();`

Деструктор. Уничтожает данные.

***

`BinaryAsset& operator=(const BinaryAsset& asset);`

Оператор копирования, копирует данные.

***

`char* GetData() const;`

Возвращает указатель на данные ассета.

***

`UInt GetDataSize() const;`

Возвращает размер данных ассета в байтах.

***

`void SetData(char* data, UInt size);`

Копирует данные в ассет.

***

`Ptr<MetaInfo> GetMeta() const;`

Возвращает мета-данные.

***

`const char* GetFileExtensions() const;`

Возвращает список расширений файла ассета: "bin".

***

### Приватные поля

`char* mData`

Массив данных.

***

`UInt mDataSize`

Размер данных в байтах.

***

### Приватные методы

`void LoadData(const String& path);`

Загружает массив данных.

***

`void SaveData(const String& path);`

Сохраняет массив данных.