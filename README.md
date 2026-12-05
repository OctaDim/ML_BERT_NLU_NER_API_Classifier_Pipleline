# Phrase classification with BERT

[English](README_ENG.md) · [Русский](README_RU.md) · [English (PDF)](README_ENG.PDF) · [Русский (PDF)](README.PDF)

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

PDF guide: prediction → data → training and evaluation → repository map → startup → API walkthrough. The labeling unit is a phrase. The master branch exposes no named-entity recognition endpoint.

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
| bert_checkset_test_model/ | Accept an evaluation file and return its name and Redis key. Request the detailed report using the uploaded filename. |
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

## Two files for one experiment

This example distinguishes two intents: cancel an appointment (cancel) and reschedule it (move). Save the CSV blocks in your current directory under the names shown. The evaluation file uses different phrases.

### train.csv

```csv
text,category
cancel my appointment,cancel
i will not be coming,cancel
move my visit to friday,move
can we change the time,move
```

### check.csv

```csv
text,category
please cancel the visit,cancel
remove my booking,cancel
book me for tomorrow instead,move
i cannot make it today,move
```

Both uploads use UTF-8 CSV with a comma delimiter and an unquoted text,category header. The parser skips the first row if it contains no double quotes. Each following row needs two nonempty fields: the phrase and the category name. The parser trims whitespace and lowercases both fields.

| Upload format | How the first row is read |
| --- | --- |
| CSV · text/csv | Use an unquoted header on the first line as shown above. |
| XLSX / XLS | Put data in the first two cells on the first row. The reader uses no header. |
| TXT · text/plain | Start with data. For simple phrases containing no commas, separate the fields with a comma. |

[utils_common/class_file_validate_read.py](utils_common/class_file_validate_read.py)

## Upload labeled examples

Upload train.csv and inspect the list of skipped rows. The new categories field identifies categories added by this upload.

### Client setup for the requests below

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

Run the Python blocks in the same session after starting the API. Set BERT_API to your service URL including /bert. Response excerpts below use illustrative values.

### 1   Upload train.csv · multipart/form-data

```python
added = upload("bert_add_text_category_file", "train.csv")
print(added["new categories"], added["empty error skipped rows"])
```

### HTTP 200

```json
{"message": "BERT text-category csv added [OK]",
 "new categories": ["cancel", "move"], "empty error skipped rows": []}
```

## Train and monitor the job

The training request reads the dataset on the server. Keep the dataset name from the response so you can find your job in the list and wait for the weights to be saved before evaluation.

### 2   Start training and save the model · JSON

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

### 3   Check that the trained model was saved · JSON

```python
tasks = post("bert_get_train_tasks_list", json=auth)["tasks_sorted_list"]
print([t["train_status"] for t in tasks if t["dataset_name"] == dataset])
```

Repeat the last request until your dataset_name shows “Model training and saving completed”. HTTP 202 acknowledges that the job has been scheduled.

### HTTP 200 · completed job

```json
{"tasks_sorted_list": [{
  "dataset_name": "updated_dataset_01_12_2026_10_00_00_000000-12345",
  "train_status": "Model training and saving completed"}]}
```

[fast_api/app_bert_train_model/router_bert_train_model.py](fast_api/app_bert_train_model/router_bert_train_model.py) · [fast_api/app_get_all_train_tasks_list/router_all_train_tasks_list.py](fast_api/app_get_all_train_tasks_list/router_all_train_tasks_list.py)

## Evaluate held-out phrases

After saving the model, upload check.csv for the same account. An active direct rule for a phrase also contributes to the evaluation. Use a distinct evaluation filename for each run to keep its Redis record separate.

### 4   Start evaluation · multipart/form-data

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

### 5   Check evaluation status · JSON

```python
runs = post("bert_get_all_checksets_result", json=auth)["checksets_results"]
print([r.get("checkset_complete_status") for r in runs.values()
       if r.get("checkset_redis_name") == key])
```

Repeat the status request until the record with your key shows complete. Then request details using the uploaded filename. The handler adds the Redis prefix internally and builds a PNG from the per-row results.

### 6   Read the result · JSON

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

## Read the confusion matrix

Consider an illustrative outcome for the four rows of check.csv, in file order. The predictions below show how per-row results become matrix counts and an accuracy percentage.

| Phrase | Expected → predicted |
| --- | --- |
| please cancel the visit | cancel → cancel |
| remove my booking | cancel → cancel |
| book me for tomorrow instead | move → move |
| i cannot make it today | move → cancel |

### Phrase counts · rows are expected, columns are predicted

| Expected / predicted | cancel | move |
| --- | ---: | ---: |
| cancel | 2 | 0 |
| move | 1 | 1 |

One move phrase landed in cancel. The diagonal contains three correct predictions, giving (2 + 1) / 4 = 75% accuracy. Different training runs or account rules can produce different counts.

### 7   Fetch the PNG via the API · HTTP 200

```python
import base64

image = post("bert_get_confusion_matrix", json={
    "auth_data": auth,
    "conf_mtrx_data": {"conf_mtrx_filename": report["conf_mtrx_filename"]}})
header, payload = image["img_base64_content"].split(",", 1)
assert header == "data:image/png;base64"
Path("check.png").write_bytes(base64.b64decode(payload, validate=True))
```

### Response excerpt · PNG payload abbreviated

```json
{"conf_mtrx_filename": "check.png",
 "img_base64_content": "data:image/png;base64,iVBORw0KGgo…"}
```

[fast_api/app_get_confusion_matrix/router_get_confusion_matrix.py](fast_api/app_get_confusion_matrix/router_get_confusion_matrix.py)
