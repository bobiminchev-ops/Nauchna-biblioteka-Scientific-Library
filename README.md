# Научна библиотека v0.12 — Full Offline / Scientific Library

[![GitHub Downloads](https://img.shields.io/github/downloads/bobiminchev-ops/Nauchna-biblioteka-Scientific-Library/total?style=for-the-badge&logo=github&logoColor=white&label=DOWNLOADS&color=2ea44f)](https://github.com/bobiminchev-ops/Nauchna-biblioteka-Scientific-Library/releases/latest)


[![Download Latest](https://img.shields.io/badge/DOWNLOAD_LATEST-v0.12_OFFLINE-2ea44f?style=for-the-badge&logo=github&logoColor=white&labelColor=238636)](https://github.com/bobiminchev-ops/Nauchna-biblioteka-Scientific-Library/releases/latest)

**Изтегляне и подготовка на пакета:** Изтеглете последния архив от секция или от зеления бутон: **[Releases (Latest)](https://github.com/bobiminchev-ops/Nauchna-biblioteka-Scientific-Library/releases/latest)** (или използвайте комплектования `FULL_OFFLINE.zip`, създаден чрез `BUILD_OFFLINE.bat`) и го прехвърлете на новия компютър (например чрез USB флаш памет).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25128883.svg)](https://doi.org/10.5281/zenodo.25128883)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue)
![Mode](https://img.shields.io/badge/Mode-100%25%20Offline-brightgreen)
![Database](https://img.shields.io/badge/Database-SQLite3-lightgrey)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Български:** Настолна научна библиотека за дигитално каталогизиране, OCR индексиране на книги и бързо пълнотекстово търсене по дума. Версия **v0.12 (Full Offline)** е предназначена за пълна офлайн инсталация на компютри без интернет достъп чрез предварително комплектован пакет (`BUILD_OFFLINE.bat`).

**English:** Desktop scientific library system for book encoding, OCR indexing, and fast full-text word search. Version **v0.12 (Full Offline)** provides a self-contained offline installer package built via `BUILD_OFFLINE.bat` for air-gapped or offline Windows 10/11 x64 workstations.

---

## Офлайн инсталация на нов компютър / Offline Installation (Windows 10/11 x64)

1. **Подготовка на пакета:** Използвайте комплектования архив `FULL_OFFLINE.zip` (създаден успешно чрез `BUILD_OFFLINE.bat`) и го прехвърлете на новия компютър (например чрез USB флаш памет).
2. **Разархивиране:** Разархивирайте архива напълно в записваема локална директория.
3. **Инсталиране без интернет:** Изключете интернет връзката и стартирайте **`INSTALL.bat`**, след което потвърдете с **`y`**.
   > **Важно:** Не инсталирайте ръчно Python, Tesseract или допълнителни библиотеки — всички зависимости са включени в офлайн пакета. Единствено при липса на *Visual C++ Runtime* Windows ще поиска администраторско разрешение.
4. **Завършване:** При успешна инсталация приложението се стартира автоматично и създава пряк път на работния плот.

---

## Ежедневна работа и пренос на базата данни / Daily Launch & Database Migration

* **Стартиране:** Използвайте създадения пряк път на работния плот или стартирайте директно **`START.bat`** в директория `%LOCALAPPDATA%\ScienceLibrary`.
* **Местоположение на базата данни:** `%LOCALAPPDATA%\ScienceLibrary\app\library.sqlite3`.
* **Прехвърляне от стара инсталация:** Програмата не извършва автоматично пренасяне на стара база данни. За ръчна миграция:
  1. Затворете напълно и старата, и новата програма.
  2. Направете резервно копие на файла `library.sqlite3` (заедно с придружаващите `-wal` и `-shm` файлове, ако са налични).
  3. Копирайте базата в `%LOCALAPPDATA%\ScienceLibrary\app\`.
  4. Уверете се, че файловите пътища към самите книги са достъпни и на новия компютър. **Не изтривайте оригиналните файлове на книгите.** При преинсталиране на приложението съществуващата потребителска база не се презаписва.

---

## Системни пътища и скриптове / Architecture & Paths

| Компонент / Component | Път или файл / Path or File | Описание / Description |
| :--- | :--- | :--- |
| **Offline Builder** | `BUILD_OFFLINE.bat` | Генерира самостоятелния инсталационен пакет `FULL_OFFLINE.zip`. |
| **Offline Installer** | `INSTALL.bat` | Инсталира Python, Tesseract и всички зависимости изцяло офлайн. |
| **Application Launcher** | `%LOCALAPPDATA%\ScienceLibrary\START.bat` | Стартира инсталираната научна библиотека. |
| **SQLite Database** | `%LOCALAPPDATA%\ScienceLibrary\app\library.sqlite3` | Съхранява каталога, индексирания текст и метаданните. |

---

## Автор и лиценз / Author & License

* **Author:** Boris G. Minchev (`GTBM Labs`) | ORCID: `0009-0006-5773-6651`
* **License:** MIT License
