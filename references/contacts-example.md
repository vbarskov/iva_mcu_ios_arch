# Примеры в messenger

## I12ContactAdd

Снимок реализации VCSMOB-16044 — `d7b868fcb13d3d2b89071c331b71d31e10b810bf` (!537). В серии !535 подготовил запросы, сортировку и модели, !536 добавил логику поиска, пагинации, приглашений и нижнего состояния списка, !537 подключил экран. КЗС !538 оформил контроль серии. Имена и пути ниже приводятся для этого снимка. В другой ветке сверяй их с исходниками.

| Узел | Реальная ответственность |
|---|---|
| `Modules/I12ContactAdd` | Корень семейства с общими `Candidate`, `Address`, `Page`, строками и метаданными зависимостей |
| `I12ContactAddCanvas` | Получает события появления и исчезновения из UIViewController, управляет видимостью системной панели, встраивает Content |
| `I12ContactAddContent` | Собирает список, поиск, кнопки и нижнюю часть. Небольшой `Component` отображает проекции и отправляет `Intent`. Подмодуль написан вручную и обходится без YML |
| `I12ContactAddSearch` | Ведёт запрос и ревизию, классифицирует адрес через внедрённую функцию и запрашивает замену запроса Paging |
| `I12ContactAddPaging` | Ведёт текущую загрузку, смещения, повтор, обновления статусов, ревизии запросов и результирующий список |
| `I12ContactAddData` | Загружает страницы и отправляет приглашения. Исполнители преобразуют сетевые ответы в типы семейства |
| `I12ContactAddSorting` | Сортирует страницу, объединяет совпадения и отдаёт её контроллеру Paging |
| `I12ContactAddInvitations` | Ведёт состояние приглашений и уведомлений, выдаёт команды Data и изменения статуса Paging |
| `I12ContactAddFooter` | Выводит состояние нижней части из снимков Search и Paging |
| `I12ContactAddNavigation` | Выбирает команду закрытия, открытия карточки и создания личного контакта |
| `Modules/I12ContactAddSlot/src/I12ContactAddSlot.swift` | Собирает World и сервисы, соединяет типизированные каналы, удерживает сервисы и подписки на время жизни экрана |

Все подмодули этого семейства с генерацией используют свою декларацию версии 2. `Sources/Ucim/Ucim.App.swift` внедряет реальные сетевые и навигационные адаптеры и открывает контроллер Canvas. Слот создаёт экземпляр контроллера как часть композиции. Сам Canvas получает события UIKit и определяет видимость панели через свою модель.

### Как поиск доходит до списка

1. `I12ContactAddContent` передаёт `Intent.setQuery` в Slot. Slot направляет событие в Search на главной очереди.
2. В `I12ContactAddSearch.Shoulds.swift` решение нормализует запрос, выдаёт следующую ревизию и параметры задержки. `I12ContactAddSearch.yml` связывает это решение с классификацией адреса и выдачей `.replaceQuery` в Paging.
3. `I12ContactAddPaging.Shoulds.swift` решает, нужно ли загрузить новую страницу, повторить запрос или отменить загрузку. Paging формирует `I12ContactAddData.Command`.
4. Slot передаёт команду в Data. `I12ContactAddData.yml` привязывает действие к `executePageCommand`. Метод из `I12ContactAddData.swift` запускает запрос. `switchToLatest` в потоке Data заменяет предыдущую работу при смене команды.
5. Slot возвращает `Data.Response` во вход `.pageFinished` модуля Paging. Paging проверяет ревизию, выдаёт `sortRequest` и через Slot получает обратно `sortedPage`. Его решение проверяет актуальность перед включением страницы в список.
6. Content наблюдает за проекцией обновлённого состояния. Footer отдельно рассчитывает состояние нижней части.

Ищи связи по строкам `dataWorld.response`, `pagingWorld.command`, `pagingWorld.sortRequest` и `sortingWorld.sortedPage` в файле Slot. Для входа Close проследи путь от `Navigation.didClose` до отмены Paging, Search и Invitations. Если улучшение требует нового API, сначала проверь существующий `Net.Publisher` и действие из `I12ContactAddData.yml`.

### Границы интерфейса

Карточка профиля и корневой список контактов пользуются общей UIKit-панелью навигации. В снимке обе точки явно включают её при появлении. Проверяемые места — `Modules/I12/I12Canvas/src/I12Canvas.VC.swift` и `ProfileInfoViewController` в `Sources/Ucim/Obsolete/ContactListStory/ContactListStory.swift`. Это отдельный маршрут от отрисовки кнопки «Назад». Значок задан в `I12.Images.swift`, оформление в двух представлениях, а проверка доступности Liquid Glass в `Modules/OftenX/src/Often.View.swift`. Порядок вызовов UIKit и вид панели на устройстве проверяй отдельно, если это разрешено в задаче.

## Другие примеры

- `Modules/C7Invitations` показывает устройство экрана приглашений со своими Canvas, Content, Data, Paging, Sorting, Reload и Cache. `Modules/C7InvitationsSlot/src/C7InvitationsSlot.swift` строит World, удерживает сервисы и подключает кеш. Для чистого представления открой `C7InvitationsContent/src/C7InvitationsContent.V.swift`. Для ручного UI-эффекта открой `C7InvitationsCanvas/src/C7InvitationsCanvas.SectionUI.swift`.
- `Modules/C3Call` и `Modules/C3CallSlot/src/C3CallSlot.swift` используются для проверки границ между небольшими сервисами, UI-контейнером и активными ресурсами. Сверяй детали с `Documents/Architecture.md`. Исторические исключения этого примера проверяй по правилам своего сценария.
