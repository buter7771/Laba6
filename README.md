# Лабораторная работа №6: Модели ARIMA и их модификации для анализа временных рядов

##  Описание работы

В данной лабораторной работе реализовано прогнозирование временного ряда с использованием моделей:

- **ARIMA** (AutoRegressive Integrated Moving Average)
- **SARIMA** (Seasonal ARIMA)
- **SARIMAX** (SARIMA with eXogenous variables)
- **Auto_arima** (автоматический подбор параметров)

**Датасет:** Daily Minimum Temperatures (3650 наблюдений, 1981-1990)

**Источник:** Ежедневные минимальные температуры в Австралии

---

##  Структура проекта
laba6/
├── data/
│ └── daily-min-temperatures.csv # исходные данные
├── notebooks/
│ └── lab6_analysis.ipynb # Jupyter Notebook с кодом
└── README.md # описание проекта
