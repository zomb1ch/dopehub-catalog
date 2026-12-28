# Каталог модулей DopeHub

Файл [`catalog.json`](catalog.json) в ветке `main` — источник списка модулей для DopeHub.
Приложение загружает его по адресу:

```text
https://raw.githubusercontent.com/zomb1ch/dopehub-catalog/main/catalog.json
```

Сейчас в каталоге:

| Модуль | Репозиторий |
|---|---|
| Быстрые заметки (`com.dopehub.notes`) | [zomb1ch/dopehub-notes](https://github.com/zomb1ch/dopehub-notes) |
| Пульс системы (`com.dopehub.pulse`) | [zomb1ch/dopehub-pulse](https://github.com/zomb1ch/dopehub-pulse) |

## Добавить свой модуль

1. Опубликуйте модуль в отдельном репозитории по
   [руководству](https://github.com/zomb1ch/dopehub/blob/main/docs/MODULE_GUIDE.md).
2. Добавьте объект в массив `modules` файла `catalog.json`:

   ```json
   {
     "id": "com.example.myproject",
     "name": "Мой проект",
     "version": "1.0.0",
     "summary": "Короткое описание.",
     "description": "Подробное описание.",
     "author": "Автор",
     "category": "Утилиты",
     "icon": "sparkles",
     "accent": "#A78BFA",
     "repo": "zomb1ch/dopehub-myproject",
     "homepage": "https://github.com/zomb1ch/dopehub-myproject"
   }
   ```

3. Закоммитьте изменения в `main`. В DopeHub нажмите «Обновить каталог» на странице
   «Модули» или сохраните настройки GitHub.

`version` в каталоге справочная: при установке и обновлении DopeHub берёт версию из
последнего GitHub Release репозитория модуля.
