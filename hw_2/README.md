# ДЗ 2. FashionMNIST на PyTorch Lightning

В [ноутбуке](hw_2.ipynb) обучил свёрточную сеть и разобрал ошибки на тесте. Для проверки взял веса с 10-й эпохи, когда потери на валидации были минимальными.

| Выборка | Cross-entropy | Macro F1 | Macro ROC AUC |
|---|---:|---:|---:|
| Валидация | 0,17575 | 0,94137 | 0,99720 |
| Тест | 0,20710 | 0,93130 | 0,99623 |

## Как запустить

Проверял с Python 3.12 на Mac с MPS. Окружение можно создать из корня репозитория.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
cd hw_2
python -m pip install -r requirements.txt
```

Для просмотра готовых графиков достаточно запустить TensorBoard из папки `hw_2` и открыть в браузере адрес из терминала.

```bash
tensorboard --logdir logs
```

Для повторного обучения откройте `hw_2.ipynb` с ядром из `.venv` и выполните все ячейки. Запустить весь ноутбук можно и из терминала в папке `hw_2`.

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 hw_2.ipynb
```

При первом запуске ноутбук скачает [FashionMNIST](https://github.com/zalandoresearch/fashion-mnist) в `data/`. Веса лучшей модели и логи новых запусков сохраняются в `runs/fashion/`. Для сравнения этих запусков в TensorBoard подойдёт `tensorboard --logdir runs/fashion`.

Seed зафиксирован. Lightning автоматически выбирает доступное устройство. На другом оборудовании метрики и момент ранней остановки могут немного отличаться.
