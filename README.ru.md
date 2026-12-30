# Omaspaces

[English](README.md)

Рабочие столы на панели [Omarchy](https://omarchy.org): вместо номеров логотипы программ, которые на них открыты.

<img src="assets/spaces.webp" width="560" alt="Пять столов на панели: терминал и браузер, Telegram, ещё три программы и два пустых">

- **Логотипы**: программы на этом столе, до трёх.
- **Оранжевая черта**: стол, где ты сейчас.
- **Красная черта**: там что-то ждёт внимания.
- **Точка**: пустой стол.

Щёлкни по столу, чтобы перейти. Терминал с Claude Code или Codex получает свой логотип, так что нужный находится сразу.

## Установка

```sh
omarchy plugin add https://github.com/niteover/omaspaces.git --enable
```

Нужна Omarchy 4 (проверялся на 4.6). Встаёт в левую часть панели. Обычные столы Omarchy остаются рядом, пока их не выключишь:

```sh
omarchy plugin disable omarchy.workspaces
```

## Обновление и удаление

```sh
omarchy plugin update niteover.omaspaces
omarchy plugin remove niteover.omaspaces
omarchy plugin enable omarchy.workspaces
```

Последняя строка вернёт обычные столы, если ты их выключал.

## Если у программы не тот логотип

Незнакомые программы получают общий значок. Напиши в [Issues](https://github.com/niteover/omaspaces/issues) и приложи класс окна из `hyprctl clients`, или добавь сам: SVG в `icons/logos` и строку в `icons/icons.json`.

## Что он читает

Список открытых окон и запущенных программ на твоём компьютере, чтобы подобрать логотипы. Ничего не сохраняет и не отправляет.

## Подходит к нему

- [Omapult](https://github.com/niteover/omapult): пульт на одной клавише
- [Тема Omapult](https://github.com/niteover/omarchy-omapult-theme): те же цвета во всей системе
- [Omabrow](https://github.com/niteover/omabrow): живой вырез камеры на MacBook
- [Омари](https://github.com/niteover/omarchy-omari): помощница, с которой можно говорить и переписываться

## Лицензия

MIT. Логотипы программ принадлежат их владельцам.
