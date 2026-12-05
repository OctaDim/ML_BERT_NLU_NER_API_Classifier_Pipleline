# Классификация фраз с BERT

[English](README_ENG.md) · [Русский](README_RU.md) · [English (PDF)](README_ENG.PDF) · [Русский (PDF)](README.PDF)

Клиент передаёт фразу и данные аккаунта в FastAPI и получает одну категорию для всей фразы. Категорию задаёт правило аккаунта или выбирает многоязычная модель BERT.

### Как сервис связан с источниками и хранилищами

```mermaid
flowchart TD
    client["Клиент · JSON и файлы"]
    cache["Локальный кэш BERT"]
    api["FastAPI · ClassifierBERT"]
    pg["PostgreSQL"]
    red["Redis"]
    disk["WORKING_DATA/"]
    client --> api
    cache --> api
    api --> pg
    api --> red
    api --> disk
```

| Компонент | Что проходит через соединение |
| --- | --- |
| HTTP API | Фразы для прогноза, размеченные примеры для обучения и контрольные файлы. |
| PostgreSQL / asyncpg | Аккаунты, наборы данных, категории, тексты, прямые правила и пути к версиям модели. |
| Redis | Фоновые задачи записывают ход обучения и результаты проверки. API читает их по ключу. |
| Локальный диск | Стартовые CSV и кэш предобученной модели служат входами. Обученные модели, обновлённые CSV и изображения матриц сохраняются на диске. |

Навигация по PDF: прогноз → данные → обучение и оценка → карта проекта → запуск → пример работы с API. В текущем API единица разметки — фраза. Маршрут для выделения именованных сущностей в master отсутствует.

[main.py](main.py) · [configs/settings.py](configs/settings.py)

## Путь одной фразы

POST /bert/bert_predict_single_text/ принимает три вложенных объекта. Учётные данные API проверяются отдельно от аккаунта, которому принадлежат правила.

```mermaid
flowchart TD
    q["Аккаунт + фраза"]
    db["Поиск в direct_predict"]
    hit["Есть правило · категория из БД"]
    miss["Нет правила · BERT → argmax"]
    out["JSON · predicted_category"]
    q --> db
    db --> hit
    db --> miss
    hit --> out
    miss --> out
```

### Тело запроса · пример

```json
{
  "auth_data": {
    "username": "<api-user>",
    "password": "<api-password>"
  },
  "account_data": {
    "account_id": "demo",
    "account_username": "demo"
  },
  "predict_data": {
    "text_phrase": "Хочу перенести запись"
  }
}
```

PostgreSQL ищет активную запись по account_id, account_username и direct_text. При нескольких совпадениях берётся самая новая. Если правила нет, токенизатор готовит тензоры, а модель выбирает индекс с максимальным логитом и возвращает имя категории. Пустая строка получает HTTP 406.

[fast_api/app_predict_text/router_predict_single_text.py](fast_api/app_predict_text/router_predict_single_text.py) · [db_postgres/postgres_queries/qry_get_direct_category_by_text.py](db_postgres/postgres_queries/qry_get_direct_category_by_text.py)

## Данные и связи таблиц

Набор данных связывает исходные примеры с каталогами сохранённых моделей. На схеме стрелка ведёт от родительской таблицы к таблице с внешним ключом.

```mermaid
flowchart TD
    cust["customer"]
    ds["dataset"]
    cat["label_category"]
    trained["trained_model"]
    prior["before_reinit_model"]
    text["label_text"]
    cust --> ds
    ds --> cat
    ds --> trained
    ds --> prior
    cat --> text
```

Правила direct_predict хранятся отдельно. Они связывают текст с готовой категорией в контексте аккаунта и действуют уже при следующем поиске активного правила.

### Стартовый набор

| Файл | Как читать строку |
| --- | --- |
| prod_labels_categories.csv | label → category. Числовому классу 0 соответствует «api initial category». |
| prod_texts_labels.csv | text → label. Пример «api initial text» относится к классу 0. |
| direct_categories_texts.csv | direct_text → direct_category. Поля аккаунта задают область правила. |

В каждом из трёх CSV в master по одной строке данных. Для обучения различимым классам добавьте свои категории и размеченные фразы.

[ML_BERT_train_datasets/product_init_train_dataset](ML_BERT_train_datasets/product_init_train_dataset) · [db_postgres/postgres_models](db_postgres/postgres_models)

## Обучение и оценка

Обучение изменяет модель. Проверка прогоняет размеченный файл через тот же выбор между прямым правилом и моделью, что и обычный прогноз.

```mermaid
flowchart TD
    train["Примеры и категории"]
    check["Контрольный файл"]
    fit["Токенизация → AdamW"]
    test["Эталон ↔ прогноз"]
    weights["Каталог модели"]
    log["Redis · статус и результат"]
    train --> fit
    check --> test
    fit --> weights
    fit --> log
    test --> log
```

| POST под /bert/ | Действие |
| --- | --- |
| bert_add_text_category_file/ | Загрузить размеченные фразы. Для одиночной пары используйте bert_add_text_category/. |
| bert_train_model/ | Собрать датасет и поставить обучение в BackgroundTasks. По умолчанию save_model_after_train включает сохранение. |
| bert_get_all_train_tasks_list/ | Прочитать состояния обучения. Параметры по умолчанию: batch 8, learning rate 0.00005, до 100 эпох. |
| bert_checkset_test_model/ | Принять файл проверки и вернуть его имя и ключ Redis. Для подробного отчёта передайте исходное имя файла. |
| bert_get_checkset_result/ | Прочитать результаты и построить матрицу. bert_get_confusion_matrix/ возвращает сохранённое изображение в JSON как PNG в base64. |

Accuracy — округлённый процент совпадений с эталоном по всем строкам файла. Эта метрика учитывает прямые правила. В матрице строки соответствуют эталонным классам, столбцы — предсказанным.

[ML_BERT_classifier/class_bert.py](ML_BERT_classifier/class_bert.py) · [fast_api/app_checkset_model_test/func_checkset_model_test_background.py](fast_api/app_checkset_model_test/func_checkset_model_test_background.py)

## Карта репозитория

От main.py можно проследить путь до обработчика запроса, класса модели и конкретного SQL-запроса. Стартовые данные находятся под контролем версий, рабочие версии создаются во время выполнения.

```text
.
├── main.py
├── configs/                       settings.py
├── fast_api/                      app_predict_text/, app_bert_train_model/, …
├── ML_BERT_classifier/            class_bert.py, init_bert.py
├── ML_BERT_models/                model_bert_init_pretrained/
├── ML_BERT_train_datasets/        product_init_train_dataset/
├── db_postgres/                   postgres_models/, postgres_queries/, …
├── db_redis/                      redis_async_conn/, redis_funcs/
├── utils_common/                  class_file_validate_read.py, …
├── utils_specific/                class_csv_texts_labels.py, …
├── meta_classes/                  singlton_meta.py
├── _docs/                         _docs_server_linux/, …
└── requirements.txt
```

### Что появляется в WORKING_DATA/

| Каталог | Содержимое |
| --- | --- |
| trained_product_bert_models/ | Сохранённые версии модели и токенизатора для последующей загрузки. |
| updated_product_train_datasets/ | Обновлённые CSV с категориями, текстами и правилами. |
| confusion_matrices_images/ | PNG, который строит обработчик результата проверки. |
| last_saved_model_ini_file/ · last_saved_dataset_ini_file/ | Файлы с путями к последней модели и датасету. |

Для разбора ответа API начните с каталога fast_api/app_predict_text/. Поведение модели определяет ML_BERT_classifier/class_bert.py, а выбор последней сохранённой версии при старте — ML_BERT_classifier/init_bert.py.

[ML_BERT_classifier/init_bert.py](ML_BERT_classifier/init_bert.py) · [fast_api](fast_api) · [utils_specific](utils_specific)

## Первый запуск

Для запуска нужны работающие PostgreSQL и Redis, локальные INI-файлы и кэш базовой модели. main.py инициализирует таблицы и модель. Сами серверы баз данных запускаются отдельно.

### 1   Конфигурация в корне репозитория

| Файл | Секция и обязательные параметры |
| --- | --- |
| .configs_api.ini | API_unix_localhost_127_0_1_1_8000: API_HOST, API_PORT, API_USERNAME, API_PASSWORD. |
| .configs_postgres.ini | Postgres_unix_localhost_127_0_1_1_8000: POSTGRES_HOST, POSTGRES_PORT, POSTGRES_DB_NAME, POSTGRES_USER, POSTGRES_PASSWORD. |
| .configs_redis.ini | Redis_any_ip_prod_configs: REDIS_HOST, REDIS_PORT, REDIS_DATABASE, REDIS_PASSWORD. |

Пример секций для локального Linux. Профиль зависит от адреса и платформы. Создайте базу PostgreSQL и разрешите пользователю создавать таблицы.

### 2   Окружение и веса

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

В Git нет весов модели. Первый запуск читает локальный кэш Hugging Face (local_files_only=True). Перед запуском заполните его командой ниже.

```bash
huggingface-cli download bert-base-multilingual-cased \
  config.json vocab.txt tokenizer.json tokenizer_config.json model.safetensors \
  --cache-dir ML_BERT_models/model_bert_init_pretrained
```

### 3   Запуск и проверка

```bash
python main.py
```

Откройте /docs на настроенных API_HOST и API_PORT. Отправьте запрос со страницы 2 и проверьте predicted_category.

[configs/settings.py](configs/settings.py) · [requirements.txt](requirements.txt)

## Два файла для одного эксперимента

Пример различает два намерения: отменить запись (cancel) и перенести её (move). Сохраните блоки CSV в текущей папке под указанными именами. В контрольном файле используются другие фразы.

### train.csv

```csv
text,category
отмените мою запись,cancel
я не приду,cancel
перенесите на пятницу,move
можно на другое время,move
```

### check.csv

```csv
text,category
прошу отменить визит,cancel
снимите мою бронь,cancel
запишите меня на завтра,move
сегодня уже не успеваю,move
```

CSV для обоих запросов: UTF-8, разделитель — запятая, первая строка text,category без кавычек. Парсер пропускает первую строку, если в ней нет двойных кавычек. В каждой следующей строке нужны два непустых поля: фраза и имя категории. Парсер удаляет крайние пробелы и приводит оба поля к нижнему регистру.

| Формат загрузки | Как читается первая строка |
| --- | --- |
| CSV · text/csv | Оставьте первую строку заголовком без кавычек, как в примере. |
| XLSX / XLS | Начните с данных в первых двух ячейках первой строки. Чтение идёт без заголовка. |
| TXT · text/plain | Начните с данных. Для простых фраз без запятых разделите поля запятой. |

[utils_common/class_file_validate_read.py](utils_common/class_file_validate_read.py)

## Загрузка размеченных примеров

Загрузите train.csv и проверьте список пропущенных строк. Поле new categories показывает, какие категории появились при этой загрузке.

### Клиент для следующих запросов

```python
import os
from getpass import getpass
from pathlib import Path
import requests

base = os.getenv("BERT_API", "http://127.0.0.1:8000/bert").rstrip("/")
auth = {"username": input("API username: "), "password": getpass()}
account = {"account_id": "demo", "account_username": "demo"}

def post(route, **kwargs):
    r = requests.post(f"{base}/{route}/", timeout=300, **kwargs)
    r.raise_for_status()
    return r.json()

def upload(route, name):
    with open(name, "rb") as f:
        return post(route, data={**auth, **account},
                    files={"upload_file": (name, f, "text/csv")})
```

Выполняйте Python-блоки в одной сессии после запуска API. Укажите адрес своего сервиса в переменной BERT_API, включая /bert. Далее приведены сокращённые примеры ответов с иллюстративными значениями.

### 1   Загрузить train.csv · multipart/form-data

```python
added = upload("bert_add_text_category_file", "train.csv")
print(added["new categories"], added["empty error skipped rows"])
```

### HTTP 200

```json
{"message": "BERT text-category csv added [OK]",
 "new categories": ["cancel", "move"], "empty error skipped rows": []}
```

## Обучение и статус задачи

Запрос обучения читает датасет на сервере. Сохраните имя из ответа, чтобы найти свою задачу в списке и дождаться сохранения весов перед проверкой.

### 2   Запустить обучение с сохранением · JSON

```python
started = post("bert_train_model", json={
    "auth_data": auth, "account_data": account,
    "train_model_data": {"save_model_after_train": True}})
dataset = started["dataset_name"]
```

### HTTP 202

```json
{"message": "BERT model training start [OK]",
 "dataset_name": "updated_dataset_01_12_2026_10_00_00_000000-12345",
 "current_status": "Model training started"}
```

### 3   Проверить сохранение модели · JSON

```python
tasks = post("bert_get_train_tasks_list", json=auth)["tasks_sorted_list"]
print([t["train_status"] for t in tasks if t["dataset_name"] == dataset])
```

Повторяйте последний запрос до статуса «Model training and saving completed» для вашего dataset_name. HTTP 202 подтверждает постановку задачи.

### HTTP 200 · завершённая задача

```json
{"tasks_sorted_list": [{
  "dataset_name": "updated_dataset_01_12_2026_10_00_00_000000-12345",
  "train_status": "Model training and saving completed"}]}
```

[fast_api/app_bert_train_model/router_bert_train_model.py](fast_api/app_bert_train_model/router_bert_train_model.py) · [fast_api/app_get_all_train_tasks_list/router_all_train_tasks_list.py](fast_api/app_get_all_train_tasks_list/router_all_train_tasks_list.py)

## Проверка на отложенных фразах

После сохранения модели загрузите check.csv для того же аккаунта. Если для фразы есть активное прямое правило, оно тоже участвует в оценке. Уникальное имя контрольного файла позволит отличить этот запуск в Redis.

### 4   Начать проверку · multipart/form-data

```python
accepted = upload("bert_checkset_test_model", "check.csv")
filename = accepted["checkset_file_name"]
key = accepted["checkset_redis_name"]
```

### HTTP 202

```json
{"message": "BERT model check-set testing start [OK]",
 "checkset_file_name": "check.csv",
 "checkset_redis_name": "test_checkset_check.csv"}
```

### 5   Проверить статус · JSON

```python
runs = post("bert_get_all_checksets_result", json=auth)["checksets_results"]
print([r.get("checkset_complete_status") for r in runs.values()
       if r.get("checkset_redis_name") == key])
```

Повторяйте запрос статуса, пока запись с вашим ключом не покажет complete. Затем запросите подробности по имени загруженного файла. Обработчик сам добавляет префикс Redis и строит PNG из построчных результатов.

### 6   Прочитать результат · JSON

```python
report = post("bert_get_checkset_result", json={
    "auth_data": auth, "checkset_data": {"checkset_filename": filename}})
result = report["checkset_result"]
print(result["accuracy"], report["conf_mtrx_filename"])
```

### HTTP 200

```json
{"checkset_result": {"checkset_complete_status": "complete",
 "all_texts_total": "4", "right_categories_total": "3", "accuracy": "75"},
 "conf_mtrx_filename": "check.png"}
```

[fast_api/app_get_checkset_result/router_get_checkset_result.py](fast_api/app_get_checkset_result/router_get_checkset_result.py)

## Как читать матрицу ошибок

Для четырёх строк check.csv рассмотрим иллюстративный результат. Фразы идут в порядке файла. Значения показывают, как перейти от построчных прогнозов к матрице и проценту совпадений.

| Фраза | Эталон → прогноз |
| --- | --- |
| прошу отменить визит | cancel → cancel |
| снимите мою бронь | cancel → cancel |
| запишите меня на завтра | move → move |
| сегодня уже не успеваю | move → cancel |

### Число фраз · строки — эталон, столбцы — прогноз

| Эталон / прогноз | cancel | move |
| --- | ---: | ---: |
| cancel | 2 | 0 |
| move | 1 | 1 |

Одна фраза класса move попала в cancel. На диагонали три верных прогноза: (2 + 1) / 4 = 75%. При другом обучении или других правилах числа могут измениться.

### 7   Получить PNG через API · HTTP 200

```python
import base64

image = post("bert_get_confusion_matrix", json={
    "auth_data": auth,
    "conf_mtrx_data": {"conf_mtrx_filename": report["conf_mtrx_filename"]}})
header, payload = image["img_base64_content"].split(",", 1)
assert header == "data:image/png;base64"
Path("check.png").write_bytes(base64.b64decode(payload, validate=True))
```

### Фрагмент ответа · данные PNG сокращены

```json
{"conf_mtrx_filename": "check.png",
 "img_base64_content": "data:image/png;base64,iVBORw0KGgo…"}
```

[fast_api/app_get_confusion_matrix/router_get_confusion_matrix.py](fast_api/app_get_confusion_matrix/router_get_confusion_matrix.py)
