## Кросс-платформенная версия программы - MangaReader.Avalonia

С версии 1.47 выпускается альфа версия с поддержкой кросс-платформенного выполнения.

## Требования

### Windows

Общие требования от netcore2 - https://docs.microsoft.com/ru-ru/dotnet/core/windows-prerequisites?tabs=netcore2x

Обязательно [Microsoft Visual C++ 2015 с обновлением 3](https://www.microsoft.com/download/details.aspx?id=52685)

### Linux

Общие требования от netcore2 - https://docs.microsoft.com/ru-ru/dotnet/core/linux-prerequisites?tabs=netcore2x

Проверена работа на Ubuntu 16.04 и Linux Mint 18.3

Для Ubuntu нужно дополнительно установить `libgdiplus`

Для Mint - `libc6-dev`

Для запуска нужно отметить файл `MangaReader.Avalonia` как исполняемый и исполнить.

### MacOS

Общие требования от netcore2 - https://docs.microsoft.com/ru-ru/dotnet/core/macos-prerequisites?tabs=netcore2x

Проверена работа на MacOS 10.13

Нужно дополнительно установить `brew install mono-libgdiplus`

Для запуска нужно отметить файл MangaReader.Avalonia как исполняемый и исполнить.

## Не работает?

Если программа не запускается на какой то конфигурации - оформляйте issue, будем разбираться вместе.