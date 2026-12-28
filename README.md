# Каталог модулей DopeHub

Файл [`catalog.json`](catalog.json) в ветке `main` — список внешних модулей для DopeHub 0.2+.
Приложение загружает его по адресу:

```text
https://raw.githubusercontent.com/zomb1ch/dopehub-catalog/main/catalog.json
```

Сейчас в каталоге:

| Модуль | Вид | Репозиторий |
|---|---|---|
| Часы и аптайм (`com.dopehub.clock`) | отдельная программа | [zomb1ch/dopehub-clock](https://github.com/zomb1ch/dopehub-clock) |
| Расширения файлов (`com.dopehub.file-extensions`) | твик Windows | [zomb1ch/dopehub-file-extensions](https://github.com/zomb1ch/dopehub-file-extensions) |
| EarTrumpet+ (`com.dopehub.eartrumpet`) | отдельная программа | [zomb1ch/dopehub-eartrumpet](https://github.com/zomb1ch/dopehub-eartrumpet) |

## Добавить свой модуль

1. Опубликуйте внешний модуль (программу, драйвер или твик) в отдельном репозитории по
   [руководству](https://github.com/zomb1ch/dopehub/blob/main/docs/MODULE_GUIDE.md).
2. Добавьте объект в массив `modules` файла `catalog.json`:

   ```json
   {
     "id": "com.example.myproject",
     "name": "Мой проект",
     "version": "1.0.0",
     "kind": "program",
     "elevated": false,
     "summary": "Короткое описание.",
     "description": "Подробное описание.",
     "author": "Автор",
     "category": "Программы",
     "icon": "app-window",
     "accent": "#7DD3FC",
     "repo": "zomb1ch/dopehub-myproject",
     "homepage": "https://github.com/zomb1ch/dopehub-myproject"
   }
   ```

   `kind`: `program` (отдельная программа), `tweak` (кастомизация Windows) или `driver`
   (драйвер устройства). `repo` — репозиторий, из последнего релиза которого хаб возьмёт `.dhmod`.

3. Закоммитьте изменения в `main`. В DopeHub нажмите «Обновить каталог» на странице «Модули».

`version` в каталоге справочная: при установке и обновлении DopeHub берёт версию из последнего
GitHub Release репозитория модуля. После установки вид модуля и необходимость UAC определяются
по его `module.json`.
