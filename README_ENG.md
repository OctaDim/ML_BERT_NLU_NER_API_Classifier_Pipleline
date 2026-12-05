# Phrase classification with BERT

[Русский](README.md) · [English](README_ENG.md) · [PDF (RU)](README.pdf) · [PDF (EN)](README_ENG.pdf)

A client sends a phrase and account details to FastAPI and receives one category for the whole phrase. An account rule can supply the category, or multilingual BERT can predict it.

### How the service connects to its data sources

```mermaid
flowchart TD
    client["Client · JSON and files"]
    cache["Local BERT cache"]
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

| Component | Data exchanged |
| --- | --- |
| HTTP API | Phrases for prediction, labeled examples for training, and uploaded evaluation files. |
| PostgreSQL / asyncpg | Accounts, datasets, categories, phrases, direct rules, and paths to model versions. |
| Redis | Background tasks record training progress and evaluation results. The API reads them by key. |
| Local disk | Seed CSV files and cached pretrained weights are inputs. Trained models, updated CSV files, and matrix images are written to disk. |

PDF guide: prediction → data → training and evaluation → repository map → startup. The labeling unit is a phrase. The master branch exposes no named-entity recognition endpoint.

[main.py](main.py) · [configs/settings.py](configs/settings.py)

## How a phrase gets its category

POST /bert/bert_predict_single_text/ accepts three nested objects. API credentials are verified separately from the account used to look up rules.

```mermaid
flowchart TD
    q["Account + phrase"]
    db["Look up direct_predict"]
    hit["Match · category from SQL"]
    miss["No match · BERT → argmax"]
    out["JSON · predicted_category"]
    q --> db
    db --> hit
    db --> miss
    hit --> out
    miss --> out
```

### Example request body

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
    "text_phrase": "I would like to reschedule"
  }
}
```

PostgreSQL looks for an active row matching account_id, account_username, and direct_text. The newest match wins. On a miss, the tokenizer builds tensors and the model maps the highest-scoring logit to a category name. An empty string returns HTTP 406.

[fast_api/app_predict_text/router_predict_single_text.py](fast_api/app_predict_text/router_predict_single_text.py) · [db_postgres/postgres_queries/qry_get_direct_category_by_text.py](db_postgres/postgres_queries/qry_get_direct_category_by_text.py)

## Data and table relationships

A dataset connects training examples with saved model directories. Each arrow points from a parent table to the table that holds the foreign key.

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

The separate direct_predict table maps a phrase to a category in the context of an account. An active rule can take effect on the next lookup.

### Seed dataset

| File | How to read a row |
| --- | --- |
| prod_labels_categories.csv | label → category. Numeric class 0 maps to “api initial category”. |
| prod_texts_labels.csv | text → label. The example “api initial text” belongs to class 0. |
| direct_categories_texts.csv | direct_text → direct_category. Account fields scope the rule. |

Each of the three CSV files on master contains one data row. Supply categories and labeled phrases for the classes you want the model to distinguish.

[ML_BERT_train_datasets/product_init_train_dataset](ML_BERT_train_datasets/product_init_train_dataset) · [db_postgres/postgres_models](db_postgres/postgres_models)

## Training and evaluation

Training updates the model. Evaluation sends a labeled file through the same rule lookup and model fallback used for ordinary predictions.

```mermaid
flowchart TD
    train["Examples and categories"]
    check["Evaluation file"]
    fit["Tokenization → AdamW"]
    test["Expected ↔ predicted"]
    weights["Model directory"]
    log["Redis · status and result"]
    train --> fit
    check --> test
    fit --> weights
    fit --> log
    test --> log
```

| POST under /bert/ | Operation |
| --- | --- |
| bert_add_text_category_file/ | Upload labeled phrases. For a single example use bert_add_text_category/. |
| bert_train_model/ | Prepare the dataset and schedule training via BackgroundTasks. By default save_model_after_train enables saving. |
| bert_get_all_train_tasks_list/ | Read training task states. Defaults are batch size 8, learning rate 0.00005, and up to 100 epochs. |
| bert_checkset_test_model/ | Accept an evaluation file and return a checkset_redis_name for result lookup. |
| bert_get_checkset_result/ | Read results and build the confusion matrix. bert_get_confusion_matrix/ returns the saved PNG encoded as base64 in JSON. |

Accuracy is the rounded percentage of file rows whose predicted category matches the reference. It includes direct-rule matches. Matrix rows are expected classes and columns are predictions.

[ML_BERT_classifier/class_bert.py](ML_BERT_classifier/class_bert.py) · [fast_api/app_checkset_model_test/func_checkset_model_test_background.py](fast_api/app_checkset_model_test/func_checkset_model_test_background.py)

## Repository map

Start at main.py to trace a request through its handler, model class, and SQL query. Seed data is versioned in Git. Working datasets and checkpoints are created at runtime.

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

### What appears under WORKING_DATA/

| Directory | Contents |
| --- | --- |
| trained_product_bert_models/ | Saved model and tokenizer versions for later loading. |
| updated_product_train_datasets/ | Updated CSV files for categories, phrases, and rules. |
| confusion_matrices_images/ | PNG charts generated by the evaluation result handler. |
| last_saved_model_ini_file/ · last_saved_dataset_ini_file/ | Files recording the last model and dataset paths. |

To trace an API response, start in fast_api/app_predict_text/. ML_BERT_classifier/class_bert.py implements prediction, while ML_BERT_classifier/init_bert.py handles startup and restoration of a saved model.

[ML_BERT_classifier/init_bert.py](ML_BERT_classifier/init_bert.py) · [fast_api](fast_api) · [utils_specific](utils_specific)

## First run

Provide running PostgreSQL and Redis services, local INI files, and a pretrained model cache. main.py initializes the tables and model. Start the database services separately.

### 1   Configuration in the repository root

| File | Section and required options |
| --- | --- |
| .configs_api.ini | API_unix_localhost_127_0_1_1_8000: API_HOST, API_PORT, API_USERNAME, API_PASSWORD. |
| .configs_postgres.ini | Postgres_unix_localhost_127_0_1_1_8000: POSTGRES_HOST, POSTGRES_PORT, POSTGRES_DB_NAME, POSTGRES_USER, POSTGRES_PASSWORD. |
| .configs_redis.ini | Redis_any_ip_prod_configs: REDIS_HOST, REDIS_PORT, REDIS_DATABASE, REDIS_PASSWORD. |

These sections apply to local Linux. The profile depends on the address and platform. Create the PostgreSQL database and grant its user permission to create tables.

### 2   Environment and weights

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Git contains no weights. Startup reads the Hugging Face cache with local_files_only=True. Populate the cache before starting the service.

```bash
huggingface-cli download bert-base-multilingual-cased \
  config.json vocab.txt tokenizer.json tokenizer_config.json model.safetensors \
  --cache-dir ML_BERT_models/model_bert_init_pretrained
```

### 3   Start and verify

```bash
python main.py
```

Open /docs on the configured API_HOST and API_PORT. Submit the request from page 2 and check predicted_category.

[configs/settings.py](configs/settings.py) · [requirements.txt](requirements.txt)
