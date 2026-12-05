# Умный дом

## Техническая задача: реализовать чтение данных датчиков, используя Django Rest Framework

**REST API** — архитектурный стиль, при котором приложение предоставляет данные по HTTP-запросам (например, `GET`) в формате JSON. Подробнее: https://ru.wikipedia.org/wiki/REST.

## Описание

У нас есть программируемые датчики, измеряющие температуру. Они хранят свои показания на сервере. Необходимо реализовать REST API, которое позволяет **получать данные** о датчиках и их измерениях.

Требуется задать две модели — они уже описаны в `models.py`:

- датчик:

  - название,
  - описание (необязательное, например, «спальня» или «коридор на 2 этаже»).

- измерение температуры:

  - ID датчика (внешний ключ),
  - температура при измерении,
  - дата и время измерения.

Для сериализаторов используйте `ModelSerializer`.

---

## Реализованно в проекте

Запросы, которые должны быть реализованы в системе (только чтение данных):

1. Получение списка датчиков. Выдаётся список с краткой информацией по датчикам: ID, название и описание.

```json
[
  {
    "id": 2,
    "name": "ESP32",
    "description": "Датчик на кухне за холодильником"
  },
  {
    "id": 1,
    "name": "ESP32",
    "description": "Датчик в спальне"
  }
]
```

2. Получение информации по конкретному датчику. Выдаётся полная информация по датчику: ID, название, описание и список всех измерений с температурой и временем.

```json
{
  "id": 1,
  "name": "ESP32",
  "description": "Датчик в спальне",
  "measurements": [
    {
      "temperature": 22.3,
      "created_at": "2021-10-23T16:44:51.432328Z"
    },
    {
      "temperature": 22.5,
      "created_at": "2021-10-23T16:45:51.091212Z"
    }
  ]
}
```


## Основные изменения

1. Изменены файлы `models.py`, `serializers.py`, `views.py` и `urls.py`.

2. Для автоматического проставления времени измерения использован аргумент `auto_now_add` (проставляется при создании).

3. Для сериализатора с подробной информацией по датчику (отображение списка измерений) используется [вложенный сериализатор](https://www.django-rest-framework.org/api-guide/serializers/#dealing-with-nested-objects). Получился такой код:

```python
class MeasurementSerializer(serializers.ModelSerializer):
    class Meta:
        model = Measurement
        fields = ['temperature', 'created_at']


class SensorDetailSerializer(serializers.ModelSerializer):
    measurements = MeasurementSerializer(read_only=True, many=True)

    class Meta:
        model = Sensor
        fields = ['id', 'name', 'description', 'measurements']
```

4. Для обработки только чтения использованы готовые generic-классы DRF: `ListAPIView` (вывод списка) и `RetrieveAPIView` (вывод одного объекта). Задействованы поле `queryset` и атрибут `serializer_class`.

## Дополнительные задания

### Прикрепление картинки к измерению

Датчики стали более продвинутыми и могут также прикреплять снимки. Добавлены nullable-поле к модели `Measurement` для сохранения изображений. https://www.django-rest-framework.org/api-guide/fields/#imagefield

Поле опциональное — некоторые датчики прикладывают фото, а некоторые — нет. Для старых датчиков ничего не ломается.


## Запуск в Docker

Нужен установленный Docker.

1. Создайте файл `.env` рядом с `manage.py`:

```text
SECRET_KEY=любая-длинная-строка
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

2. Соберите образ:

```bash
docker build -t smart-home .
```

3. Запустите контейнер:

```bash
docker run -d -p 8000:8000 --env-file .env --name smart-home-container smart-home
```

4. Загрузите тестовые данные:

```bash
docker exec smart-home-container python manage.py loaddata sample_data
```

5. Проверьте API: `http://localhost:8000/api/sensors/` или запросы из файла `requests.http`.

Полезные команды:

```bash
docker ps                                # запущенные контейнеры
docker logs smart-home-container         # логи
docker stop smart-home-container         # остановить
docker start smart-home-container        # запустить снова
docker rm smart-home-container           # удалить контейнер
```

База SQLite хранится внутри контейнера и удаляется вместе с ним.