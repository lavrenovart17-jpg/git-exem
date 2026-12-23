# Отчёт по экзаменационной практике Git и GitHub

- ФИО: Лавренов Артём Александрович
- Группа: ПИ-265
- Билет №: 2
- Репозиторий: https://github.com/lavrenovart17-jpg/git-exem

## Как я выполнил задание

Я создал репозиторий и добавил исходные файлы.

В ветке feature/logging я включил логирование.
В ветке feature/port я изменил порт на 9000 и обновил README.md.
Я сначала объединил feature/logging, затем feature/port.

## Разрешение конфликта

Конфликт возник в файле config.txt, потому что обе ветки изменяли этот файл.
Я сохранил port=9000 и logging=on, чтобы выполнить оба условия задания.

![Конфликт в config.txt](images/conflict.png)

На скриншоте видно конфликт изменений порта и логирования.

## Проверка результата

В ветке main я проверил настройки порта и логирования. Задача закрылась после объединения Pull request №3.

![Итоговый файл в main](images/final-config.png)

В config.txt указаны port=9000 и logging=on.

![Закрытое Issue](images/issue-closed.png)

Задача №1 закрыта со статусом Done.

## Ссылки

- Pull request по логированию: https://github.com/lavrenovart17-jpg/git-exem/pull/2
- Pull request по порту: https://github.com/lavrenovart17-jpg/git-exem/pull/3
- Issue: https://github.com/lavrenovart17-jpg/git-exem/issues/1