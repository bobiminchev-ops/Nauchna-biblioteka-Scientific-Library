# NETUM Book Scanner Pro v3.1 (Единен финален пакет / Unified Final Release)

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue)
![Python](https://img.shields.io/badge/Environment-Python%20.venv-green)
![AI OCR](https://img.shields.io/badge/OCR-Gemini%20API-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Български:** Настолно приложение за дигитализиране и сканиране на книги с документен скенер/камера NETUM, локално управление на настройките и интеграция с Gemini API. Всичко е обединено в една единна папка `NetumBookScanner_Pro` (можете спокойно да изтриете всички стари папки и архиви от предишните версии `v1.x`, `v2.x` и `v3.0`).

**English:** Desktop application for book digitization and scanning using NETUM document cameras, featuring live preview optimization, local persistent configuration, and Gemini API integration. Packaged as a single standalone directory `NetumBookScanner_Pro` (superseding all legacy `v1.x`, `v2.x`, and `v3.0` folders and archives).

---

## Бърза инсталация на чисто / Clean Quick Installation

1. **Разархивиране / Extract:** Разархивирайте архива `NetumBookScanner_Pro_v3.1_FINAL.zip` в локална папка (например `D:\NetumBookScanner_Pro`).
2. **Създаване на пряк път / Desktop Shortcut:** Стартирайте еднократно **`Create_Desktop_Shortcut.bat`** — скриптът автоматично изчиства старите преки пътища от работния плот и оставя само един актуален пряк път: **`NETUM Book Scanner Pro`**.
3. **Стартиране / Launch:** Стартирайте програмата от новия пряк път на работния плот или директно чрез **`Start_NetumBookScanner.bat`**:
   * **Първо стартиране:** Автоматично създава изолирана Python среда (`.venv`) за около **30 секунди**; всяко следващо стартиране отнема **1–2 секунди**.
   * **Настройки и API ключ:** Вашият Gemini API ключ и потребителските настройки се съхраняват локално в `%APPDATA%\NetumBookScanner` и се зареждат автоматично при старт.

---

## Режими на камерата / Camera Preview Modes

Настройват се от меню **`Преглед:`** под **`Камера #`**:

| № | Режим / Mode | Резолюция / Resolution | Характеристики / Behavior |
| :- | :--- | :--- | :--- |
| **1** | **8 MP директен** *(Direct 8 MP)* | `3264 x 2448` | Максимална острота на текста, без черни кадри. |
| **2** | **Балансиран 5 MP** *(Balanced 5 MP)* | `2592 x 1944` | По-плавно опресняване по USB при прелистване, без смяна на резолюцията и без черни кадри. |
| **3** | **Двурежимен** *(Dual-Mode)* | `1600 x 1200` $\rightarrow$ `8 MP` | Най-плавен преглед в реално време с автоматично превключване към 8 MP при заснемане и защита против черни кадри. |

---

## Системни пътища и файлове / Key Files & Paths

* `Start_NetumBookScanner.bat` — основен стартов скрипт на приложението.
* `Create_Desktop_Shortcut.bat` — почистване на стари преки пътища и създаване на актуален пряк път.
* `.venv\` — автоматично генерирана локална виртуална среда.
* `%APPDATA%\NetumBookScanner` — директория за конфигурационни файлове и Gemini API ключ.

---

## Автор и лиценз / Author & License

* **Author:** Boris G. Minchev (`GTBM Labs`) | ORCID: `0009-0006-5773-6651`
* **License:** MIT License
