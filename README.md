# IVA MCU iOS Architecture

Локальный плагин Codex для репозитория `messenger`. Помогает проследить, как собран модуль, выбрать границы подмодулей и проверять изменения по архитектуре «Мрак в Моделях».

| Навык | Пример запроса |
|---|---|
| [explain-module](skills/explain-module/SKILL.md) | Объясни, из чего состоит `I12ContactAdd`, кто держит сервисы и как поиск доходит до сети |
| [design-module](skills/design-module/SKILL.md) | Разложи экран по подмодулям. Покажи, кому принадлежат состояние, решения и эффекты |
| [review-module](skills/review-module/SKILL.md) | Проверь мой diff. Посмотри, где создаётся `World`, кто меняет модель и как подключён модуль к SPM |

[Справочник архитектуры](references/module-architecture.md) описывает роли и связи. [Platform и SPM](references/platform-and-packaging.md) объясняет, когда нужен YML и как подмодуль попадает в сборку. [Разбор I12ContactAdd](references/contacts-example.md) показывает реальные переходы на примере VCSMOB-16044 и указывает, что проверить в похожих модулях.

## Установка в Codex

Для установки из GitHub зарегистрируйте каталог и установите плагин.

```sh
codex plugin marketplace add git@github.com:vbarskov/iva_mcu_ios_arch.git
codex plugin add iva-mcu-ios-arch@iva-architecture-local
```

Для разработки плагина зарегистрируйте каталог командой из корня локальной копии репозитория.

```sh
codex plugin marketplace add "$PWD"
```

В интерфейсе Codex плагин находится в разделе **Plugins**, в источнике **IVA — архитектура**. После установки упомяните **IVA MCU iOS Architecture** через `@` в новом чате проекта `messenger`. Навыки используют код и документы рабочей копии. Для них достаточно локального доступа к `messenger`.

[Упаковка и локальная установка плагинов Codex](https://developers.openai.com/plugins/build/plugins)
