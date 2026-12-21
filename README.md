# Основы глубокого обучения, ИТМО

## ДЗ 1. Классификация ПО по данным из памяти

В [ноутбуке](hw_1.ipynb) сравнил несколько MLP, проверил разные положения BatchNorm и Dropout и разобрал ошибки на тесте. Графики и результаты запусков сохранены в самом ноутбуке.

[Условие задания](https://github.com/pacifikus/itmo_dl_course/blob/06061fd2a71055c69686a36980fbb38c0c4de3ac/HW/hw_1/itmo_dl_course_hw_1.md)

### Как запустить

Проверял на Python 3.12. В macOS или Linux эти команды можно выполнить из корня репозитория.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 hw_1.ipynb
```

Можно также открыть `hw_1.ipynb` в VS Code, выбрать интерпретатор из `.venv` и выполнить все ячейки по порядку.

При первом запуске ноутбук скачает [таблицу из репозитория курса](https://raw.githubusercontent.com/pacifikus/itmo_dl_course/06061fd2a71055c69686a36980fbb38c0c4de3ac/HW/hw_1/cybersequrity.csv). Для запуска без сети достаточно заранее положить файл в `data/cybersequrity.csv`.

Для обучения подойдёт CPU. При наличии CUDA ноутбук использует её автоматически. На Mac с Apple Silicon модели обучаются на CPU, а предсказания на тесте считаются на MPS. На другом устройстве значения метрик могут немного отличаться.
