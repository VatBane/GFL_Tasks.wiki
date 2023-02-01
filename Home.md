# Git useful commands
## Работа с ветками
* git branch - Посмотреть локальные ветки
* git branch -a - Посмотреть все ветки (локальные, ремоут, хэши)
* git branch BranchName - Создать ветку с названием BranchName
* git branch -d BranchName - Удалить ветку с названием BranchName
* git branch -D BranchName - Удалить ветку с названием BranchName. Флаг -D не запрашивает подтверждения
* git checkout BranchName - Переключиться на ветку с названием BranchName
* git checkout -b BranchName - Создать ветку с названием BranchName и сразу на неё переключиться
> Note: git checkout -b можно использовать как переименование ветки, но не забудьте удалить прошлую ветку.

## Трекинг файлов
* git add . - Добавить в трекинг ВСЕ файлы
* git add someFile - Добавить в трекинг только someFile
> Note: коммитить можно только файлы добавленные в трекинг

## Работа с коммитами
* git commit - Создать коммит сообщение. В этом случае открывается файлик в котором вы записываете какое-либо сообщение о проделанной работе
* git commit -m "some commit msg" - Создать коммит сообщение. Флаг -m позволяет сразу записать сообщение, не открывая файл коммита
* git reset HEAD~ - Удалить последний коммит. Не удаляет изменения в файлах
* git reset HEAD~N - Удалить последние N коммитов. Не удаляет изменения в файлах
* git reset --hard HEAD~N - Удалить коммит и (!) изменения в файлах

## Парсинг
* git status - Показывает текущий статус ветки
* git log - Показывает историю коммитов текущей ветки

## Ребейсинг
* git rebase main feature - Cделать ребейс из develop в feature
* git rebase --abort - Прервать ребейс
* git rebase --skip - Пропустить шаг в ребейсе
* git rebase --continue - Продолжить делать ребейс после каких-либо изменений

## Работа с ремоут репозиторием
* git pull - Спуллить (скачать) изменения с ремоута на локальное хранилище
* git push origin feature - Пуш ветки feature на ремоут. Тут мы явно указываем что пушим на origin (remote server) ветку feature
* git push - Пуш текущей ветки на ремоут
> Note: при пуше ветки лучше сразу указывать явно Что и Куда

## Пример работы с репозиторием
* git pull
* git checkout -b feature
* git add .
* git commit -m "Commit msg"
* git push origin feature
* git checkout develop
* git branch -D feature

