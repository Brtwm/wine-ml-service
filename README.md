# Wine Classification API

Небольшой ML-сервис на FastAPI и Gradio. По 13 результатам химического анализа вина модель определяет один из трёх классов датасета `sklearn.datasets.load_wine` и возвращает вероятности для каждого класса.

## Локальный запуск

Выполняйте команды из корня репозитория. Демо использует готовую модель `models/wine_model.pkl`, которая уже входит в репозиторий.

### Docker Compose

```bash
docker compose up --build
```

### Python 3.11

```bash
python -m venv .venv
```

Активируйте окружение через `source .venv/bin/activate` в Linux/macOS или `.venv\Scripts\Activate.ps1` в Windows PowerShell, затем запустите приложение.

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

| Адрес | Что проверить |
| --- | --- |
| [Gradio](http://127.0.0.1:8000/) | Выбрать готовый пример и посмотреть вероятности классов |
| [Swagger UI](http://127.0.0.1:8000/docs) | Отправить JSON в `POST /predict` |
| [Health check](http://127.0.0.1:8000/health) | Получить `{"status":"ok"}` |

## Пример `POST /predict`

```json
{
  "alcohol": 13.5,
  "malic_acid": 1.8,
  "ash": 2.4,
  "alcalinity_of_ash": 18.0,
  "magnesium": 105.0,
  "total_phenols": 2.7,
  "flavanoids": 2.9,
  "nonflavanoid_phenols": 0.28,
  "proanthocyanins": 1.85,
  "color_intensity": 5.5,
  "hue": 1.05,
  "od280/od315_of_diluted_wines": 3.2,
  "proline": 1180.0
}
```

Ответ содержит `predicted_class` и объект `probabilities` с ключами `class_0`, `class_1`, `class_2`. При невалидных данных API возвращает HTTP 422.

## Модель, тесты и деплой

- **Модель.** `DecisionTreeClassifier` из scikit-learn с ограниченной глубиной (`max_depth=4`). FastAPI и Gradio используют один и тот же артефакт модели.
- **Тесты.** `python -m pytest -q` проверяет прогноз, валидацию входных данных и страницу Gradio.
- **CI.** [GitHub Actions](.github/workflows/ci.yml) запускает тесты и собирает Docker-образ.
- **Деплой.** [Ручной workflow](.github/workflows/deploy.yml) публикует образ в GHCR и запускает его на настроенном VPS по SSH. Демо доступно локально, прежний сервер отключён.
