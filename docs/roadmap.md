# 5. Roadmap

| Этап | Срок | Результат |
|---|---|---|
| [1. Аудит](https://github.com/AZainabS/mlops-antifraud-system/issues/1) | Недели 1–2 | Согласованные требования |
| [2. Data Pipeline](https://github.com/AZainabS/mlops-antifraud-system/issues/2) | Недели 3–6 | Воспроизводимая подготовка данных |
| [3. MVP](https://github.com/AZainabS/mlops-antifraud-system/issues/3) | Недели 7–12 | Отчёт о качестве и Go/No-Go |
| [4. Интеграция](https://github.com/AZainabS/mlops-antifraud-system/issues/4) | Недели 13–18 | Тестовый сервис |
| [5. Запуск](https://github.com/AZainabS/mlops-antifraud-system/issues/5) | Недели 19–26 | Пилот и промышленный запуск при выполнении критериев |

```mermaid
gantt
    title План (условная дата старта)
    dateFormat YYYY-MM-DD
    axisFormat %b
    Аудит :a, 2027-01-01, 14d
    Data Pipeline :b, after a, 28d
    MVP :c, after b, 42d
    Go / No-Go :milestone, after c, 0d
    Интеграция :d, after c, 42d
    Пилот и запуск :e, after d, 56d
```

Дата на диаграмме условная; сроки отсчитываются от фактического старта.

## Предварительный бюджет (не коммерческая смета)

| Статья | млн руб. |
|---|---:|
| Вычисления | 2,5 |
| Хранение и обработка | 1,2 |
| ИБ | 1,5 |
| Лицензии | 0,8 |
| Интеграция и тестирование | 1,5 |
| Мониторинг | 1,0 |
| Резерв | 1,5 |
| **Итого** | **10,0** |

Без зарплат; статьи уточняются по тарифам и архитектуре. Продолжение после третьего месяца зависит от решения заказчика.
