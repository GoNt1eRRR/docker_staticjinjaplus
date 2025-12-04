# Порты для StaticJinjaPlus

В репозитории представлены Dockerfile'ы для сборки различных вариантов образов приложения StaticJinjaPlus.

Теги образов отражают номер версии StaticJinjaPlus и тип базового образа.

Версии приложения:

1) `0.1.0` и `0.1.1` — официальные теги релизов StaticJinjaPlus.
Эти версии доступны в GitHub-репозитории проекта и используются для сборки соответствующих образов.

2) `develop` — сборка с последнего коммита main.
Это самая свежая версия кода, которая может содержать функционал, не вошедший в релизы.

3) `latest` / `slim` — актуальные стабильные образы:
- `latest` — последняя стабильная версия на базе Ubuntu
- `slim` — последняя стабильная версия на базе python-slim


## Develop — на базе Ubuntu

Для сборки образа версии develop (ubuntu) необходимо, чтобы:

- в одном каталоге находились:

   `Dockerfile-develop-ubuntu` и папка `templates`

- Каталог с шаблонами обязательно назывался `templates`

- В папке не было лишних файлов, потому что весь её состав копируется в Docker-образ

После подготовки структуры перейдите в каталог с Dockerfile и выполните команду:

```
docker build -f Dockerfile-develop-ubuntu -t static_jinja_plus:develop-ubuntu
```

## Develop-slim — на базе python-slim

Для сборки варианта develop (python-slim) действует та же логика:

- в одном каталоге находились:

   `Dockerfile-develop-slim` и папка `templates`

- Каталог с шаблонами обязательно назывался `templates`

- В папке не было лишних файлов, потому что весь её состав копируется в Docker-образ

Для сборки используйте команду:

```
docker build -f Dockerfile-develop-slim -t static_jinja_plus:develop-slim
```

## Выбранная версия — на базе Ubuntu (без хэш проверки)

Этот вариант позволяет собрать образ любой версии StaticJinjaPlus по тегу, без проверки checksum.
Для сборки необходимо:

- Чтобы Dockerfile-ubuntu-versioned и каталог templates находились в одном месте

- Каталог с шаблонами обязательно назывался templates

- В директории не было посторонних файлов, так как весь её содержимый контент попадёт в Docker-образ

- Узнать номер нужного тега в [репозитории](https://github.com/MrDave/StaticJinjaPlus/tags) (например: 0.1.1)

После этого перейдите в каталог с Dockerfile и выполните команду:

```
docker build -f Dockerfile-ubuntu-versioned \
  --build-arg STATICJINJAPLUS_VERSION=<REPLACE_ME> \
  -t static_jinja_plus:<REPLACE_ME>-ubuntu .
```

Замените <REPLACE_ME> на номер нужного тега, например:
```
STATICJINJAPLUS_VERSION=0.1.1
```

## Выбранная версия — на базе python-slim (без хэш проверки)

Аналогичный вариант сборки, но на базе python:slim.
Требования те же:

- Чтобы Dockerfile-slim-versioned и каталог templates находились в одном месте

- Каталог с шаблонами обязательно назывался templates

- В директории не было посторонних файлов, так как весь её содержимый контент попадёт в Docker-образ

- Узнать номер нужного тега в [репозитории](https://github.com/MrDave/StaticJinjaPlus/tags) (например: 0.1.1)

Выполните команду:

```
docker build -f Dockerfile-slim-versioned \
  --build-arg STATICJINJAPLUS_VERSION=<REPLACE_ME> \
  -t static_jinja_plus:<REPLACE_ME>-slim .
```

Также замените <REPLACE_ME> на нужный тег, например:
```
STATICJINJAPLUS_VERSION=0.1.1
```


## Конкретная версия — на базе Ubuntu (с проверкой хэша)

Для сборки образа определённой версии StaticJinjaPlus с проверкой checksum используется файл Dockerfile-x.x.x-ubuntu.

Для корректной сборки необходимо:

- Чтобы Dockerfile-x.x.x-ubuntu и каталог templates находились в одном каталоге

- Каталог с шаблонами обязательно назывался templates

- В каталоге не было лишних файлов, так как весь он копируется в образ

- Перед сборкой нужно получить checksum архива версии, выполнив команду:
```
curl -sL https://github.com/MrDave/StaticJinjaPlus/archive/refs/tags/<VERSION>.tar.gz | sha256sum
```

Полученный хэш подставьте в переменную STATICJINJAPLUS_CHECKSUM.
После этого выполните команду сборки:

```
docker build -f Dockerfile-x.x.x-ubuntu \
  --build-arg STATICJINJAPLUS_VERSION=<VERSION> \
  --build-arg STATICJINJAPLUS_CHECKSUM=<CHECKSUM> \
  -t static_jinja_plus:<VERSION>-ubuntu .
```

Пример:
```
STATICJINJAPLUS_VERSION=0.1.1
STATICJINJAPLUS_CHECKSUM=30d9424df1eddb73912b0e2ad5375fa2c876c8e30906bec91952dfb75dcf220b
```


## Конкретная версия — на базе python-slim (с проверкой хэша)

Для сборки версии StaticJinjaPlus на базе python:slim с проверкой checksum используется файл Dockerfile-x.x.x-slim.

Необходимо:

- Чтобы Dockerfile-x.x.x-slim и каталог templates находились вместе

- Каталог шаблонов должен называться templates

- В директории не должно быть ненужных файлов

- Сначала вычислите checksum архива нужной версии:
```
curl -sL https://github.com/MrDave/StaticJinjaPlus/archive/refs/tags/<VERSION>.tar.gz | sha256sum
```

Подставьте полученное значение в переменную STATICJINJAPLUS_CHECKSUM, затем соберите образ:
```
docker build -f Dockerfile-x.x.x-slim \
  --build-arg STATICJINJAPLUS_VERSION=<VERSION> \
  --build-arg STATICJINJAPLUS_CHECKSUM=<CHECKSUM> \
  -t static_jinja_plus:<VERSION>-slim .
```

Пример:
```
STATICJINJAPLUS_VERSION=0.1.1
STATICJINJAPLUS_CHECKSUM=30d9424df1eddb73912b0e2ad5375fa2c876c8e30906bec91952dfb75dcf220b
```
