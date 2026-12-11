# Шаблоны ответов

Инструмент разработан для оптимизации работы с типовыми ответами при обработке инцидентов и ведении рабочей переписки. Позволяет использовать готовые шаблоны, адаптировать их под конкретную ситуацию и создавать собственные. Категории, поиск по тексту, избранное и настройка порядка помогают быстрее находить нужные заготовки, сокращать время на подготовку сообщений и поддерживать единообразие ответов.

Приложение работает локально в браузере. В проекте нет сборки, сервера и внешних библиотек: для запуска достаточно открыть файл `templates.html`.

## Демонстрация

<table>
  <tr>
    <td align="center"><img src="assets/gifs/gif1.gif" alt="Демонстрация работы приложения 1" width="320"></td>
    <td align="center"><img src="assets/gifs/gif2.gif" alt="Демонстрация работы приложения 2" width="320"></td>
  </tr>
</table>

## Скриншоты

<table>
  <tr>
    <td align="center"><img src="assets/sreenshots/main.png" alt="Главное окно" width="260"><br><sub>Главное окно</sub></td>
    <td align="center"><img src="assets/sreenshots/fields.png" alt="Шаблон с полями" width="260"><br><sub>Шаблон с полями</sub></td>
    <td align="center"><img src="assets/sreenshots/edit-mode.png" alt="Режим редактирования" width="260"><br><sub>Режим редактирования</sub></td>
  </tr>
</table>

## Технологии

**Основной стек:**
- HTML5
- CSS3
- Vanilla JavaScript (ES6+)

**Web API:**
- DOM API
- LocalStorage API
- Web Animations API
- Clipboard API
- File API
- ResizeObserver API
- Pointer Events API

**Дополнительно:**
- SVG
- CSS Animations & Transitions
- Canvas 2D API

Приложение не использует сторонние библиотеки и фреймворки.
Вся логика, стили и разметка находятся в одном HTML-файле.

## Возможности

### Шаблоны и категории

- Создание, редактирование и удаление шаблонов.
- Один шаблон можно отнести сразу к нескольким категориям. Если категория не выбрана, он попадает в «Без категории».
- Поиск одновременно по названию и тексту шаблона.
- Избранное для часто используемых ответов.
- Отдельный порядок карточек в общем списке, избранном и категориях.

### Режим редактирования

Режим включается кнопкой с карандашом в верхней части приложения. В нём появляются дополнительные элементы управления, с помощью которых можно навести порядок в коллекции.

- **Изменение шаблонов.** На карточках появляется кнопка редактирования: можно открыть шаблон и изменить его название, текст и категории.
- **Выбор нескольких элементов.** На карточках появляются маркеры выбора, а рядом с категориями — отдельные маркеры. Можно отметить несколько шаблонов и категорий, а затем удалить выбранное одним действием. Кнопка «Выбрать все» отмечает шаблоны текущего списка.
- **Удаление категорий.** При удалении категории сами шаблоны не удаляются. Если у шаблона не осталось других категорий, он перемещается в «Без категории».

Чтобы закончить работу, нажмите кнопку «Готово». Выбранные элементы и дополнительные кнопки режима редактирования скроются.

### Шаблоны с полями

Если текст сообщения почти всегда одинаковый, а меняются только некоторые значения, их можно обозначить фигурными скобками. Например:

```text
Доброго времени суток, коллеги!

Поступила заявка № {номер заявки}.

Пользователю не поступил ключ по приобретению.
Значение из БД: {значение из БД}.

Просьба проверить информацию со своей стороны.

Логи:
{логи}
```

При создании или редактировании такого шаблона включите переключатель **«Шаблон с полями»**.

При нажатии «Заполнить поля и копировать» приложение откроет отдельное поле для каждого названия в фигурных скобках. Введите или вставьте значения, проверьте результат в предварительном просмотре и скопируйте готовое сообщение.

Несколько особенностей:

- Если одно и то же название поля встречается в тексте несколько раз, вводить значение нужно только один раз — оно подставится во все места.
- Поля необязательные. Пустые значения пропускаются, а строки, в которых осталось только пустое поле, не попадают в результат.
- `Enter` переводит к следующему полю, `Shift` + `Enter` добавляет новую строку в текущем поле.
- Если включена настройка **«Переходить к следующему полю»**, после вставки значения курсор сам переходит дальше.
- Кнопка очистки сбрасывает все поля, не закрывая окно.
- Предварительный просмотр обновляется по мере заполнения.

### Вставка текста и логов

В поля можно вставлять содержимое из буфера обмена с оформлением. Поддерживаются, в частности, жирный и курсивный текст, подчёркивание, зачёркивание, размер и цвет шрифта, ссылки и моноширинный текст.

Сочетание `Ctrl` + `Shift` + `V` вставляет текст без оформления.

Настройка **«Склеивать строки при вставке»** помогает при работе с текстом, который копируется из разных источников. Приложение убирает лишние пустые строки и объединяет строки, разорванные посреди обычного текста. Для логов и кода важные переносы и отступы сохраняются.

### Интерфейс и анимации

В приложении есть анимации появления окон, перемещения карточек и категорий, состояний кнопок, избранного и других элементов интерфейса. Для них используются CSS-анимации и Web Animations API.

Если анимации мешают или приложение работает на слабом компьютере, их можно отключить в **Настройки → Отключить анимации**. Выбор сохраняется.

Также можно закрепить или открепить строку поиска, скрыть заголовок приложения и изменить число рядов категорий.

### Импорт и экспорт

В настройках можно сохранить коллекцию в JSON или загрузить её из файла.

При импорте доступны два варианта:

- **Добавить к имеющимся** — новые шаблоны добавятся к текущим; точные дубликаты будут пропущены.
- **Заменить всё** — текущая коллекция будет заменена содержимым файла. Перед заменой приложение скачает резервную копию текущих данных.

В файл экспорта входят шаблоны, избранное, порядок карточек и порядок категорий.

## Запуск

1. Скачайте `templates.html` из репозитория.
2. Откройте файл в браузере.
3. Добавляйте свои шаблоны кнопкой `+`.

На Windows приложение можно запускать в отдельном окне Microsoft Edge, без обычных вкладок и адресной строки. Инструкция и генератор команды для ярлыка находятся в [руководстве по настройке](docs/shortcut-setup.html).

## Где хранятся данные

Шаблоны и настройки сохраняются в `localStorage` браузера. Они доступны в том же браузерном профиле и на том же устройстве. Между устройствами данные автоматически не синхронизируются.

Для переноса коллекции или резервной копии используйте экспорт JSON. Очистка данных браузера может удалить сохранённые шаблоны, поэтому важную коллекцию лучше периодически экспортировать.

## Лицензия

Проект распространяется по лицензии MIT. См. файл [LICENSE](LICENSE).

---

# Response Templates

I made this app to keep recurring replies in one place instead of rebuilding the same message every time. A template can be copied as-is or filled in with changing values such as a ticket number, a value from a database, or logs.

The app runs locally in a browser. There is no build step, server, or external library: open `templates.html` to use it.

## Demo

<table>
  <tr>
    <td align="center"><img src="assets/gifs/gif1.gif" alt="Demo of the app 1" width="320"></td>
    <td align="center"><img src="assets/gifs/gif2.gif" alt="Demo of the app 2" width="320"></td>
  </tr>
</table>

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/sreenshots/main.png" alt="Main window" width="260"><br><sub>Main window</sub></td>
    <td align="center"><img src="assets/sreenshots/fields.png" alt="Template with fields" width="260"><br><sub>Template with fields</sub></td>
    <td align="center"><img src="assets/sreenshots/edit-mode.png" alt="Edit mode" width="260"><br><sub>Edit mode</sub></td>
  </tr>
</table>

## Technologies

**Core Stack:**
- HTML5
- CSS3
- Vanilla JavaScript (ES6+)

**Web APIs:**
- DOM API
- LocalStorage API
- Web Animations API
- Clipboard API
- File API
- Blob API
- URL API
- ResizeObserver API
- Pointer Events API
- Canvas 2D API

**Additional Technologies:**
- SVG
- CSS Animations & Transitions

The application uses no third-party libraries or frameworks. All markup, styles, and application logic are contained in a single HTML file.

## Features

### Templates and categories

- Create, edit, and delete templates.
- Assign a template to more than one category. Templates without a category appear under **Uncategorized**.
- Search both template titles and text.
- Mark frequently used templates as favorites.
- Keep separate card orders for the full list, favorites, and individual categories.

### Edit mode

Turn on edit mode with the pencil button at the top of the app. Additional controls appear to help you organize your collection.

- **Edit templates.** Each card gets an edit button. Use it to change the template title, text, and categories.
- **Reorder templates.** Drag a card by its handle. You can also focus a card handle and press `Ctrl` + `↑` / `↓`.
- **Select multiple items.** Cards get selection markers, and categories get their own markers. Select several templates and categories, then delete them in one action. **Select all** selects the templates in the current list.
- **Remove categories.** Removing a category does not delete its templates. If a template has no other categories, it moves to **Uncategorized**.

Press **Done** to leave edit mode. The selection and extra edit controls are cleared.

### Templates with fillable fields

When most of a message stays the same and only a few values change, mark those parts with curly braces:

```text
Hello, colleagues!

We received request No. {ticket number}.

The user has not received the purchase key.
Значение из БД: {значение из БД}.

Could you please check this on your side?

Logs:
{logs}
```

Enable **"Template with fields"** when creating or editing the template.

When you use it, the app opens a separate input area for each field name. Enter or paste the values, check the live preview, and copy the completed message.

A few details:

- If a field name appears more than once, enter its value once; it is inserted at every occurrence.
- Fields are optional. Empty values are omitted, along with lines that contain only an empty field.
- `Enter` moves to the next field; `Shift` + `Enter` inserts a new line in the current field.
- When **"Move to the next field"** is enabled, the cursor advances after you paste a value.
- The clear button resets the fields without closing the dialog.
- The preview updates as you fill in the values.

### Pasting text and logs

Text pasted from the clipboard can retain formatting, including bold, italic, underline, strikethrough, font size and color, links, and monospaced text.

Use `Ctrl` + `Shift` + `V` to paste without formatting.

The **"Join lines on paste"** setting helps when text comes from different sources. It removes extra blank lines and joins lines that were wrapped in the middle of regular text. Meaningful line breaks and indentation in logs and code are preserved.

### Interface and animations

The interface includes animations for dialogs, moving cards and categories, button states, favorites, and other UI elements. They use CSS animations and the Web Animations API.

If you prefer reduced motion or use a slower computer, turn them off under **Settings → Disable animations**. The choice is saved.

You can also pin or unpin the search bar, hide the app heading, and change the number of category rows.

### Import and export

Use Settings to export the collection to JSON or import it from a file.

Import offers two options:

- **Add to existing** — adds templates to the current collection and skips exact duplicates.
- **Replace all** — replaces the current collection with the imported one. The app downloads a backup of the current data before replacing it.

The export includes templates, favorites, card order, and category order.

## Run

1. Download `templates.html` from the repository.
2. Open it in a browser.
3. Add templates with the `+` button.

On Windows, you can open the app in a separate Microsoft Edge window without the usual tabs and address bar. See the [shortcut setup guide](docs/shortcut-setup.html).

## Data storage

Templates and settings are stored in the browser's `localStorage`. They remain in the same browser profile on the same device and are not automatically synced between devices.

Use JSON export for backup or to move your collection to another computer. Clearing browser data may remove saved templates, so export important data periodically.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
