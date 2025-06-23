# 🚀 DataVisual - Визуализатор данных 


**DataVisual** - desktop-приложение для анализа и визуализации данных.

## 🔥 Основные возможности

✔ **Поддержка форматов**: CSV, Excel (XLS/XLSX)  
✔ **15+ типов визуализаций**: от гистограмм до 3D-графиков  
✔ **Автоматический анализ данных**: определение типов, статистика  
✔ **Интерактивные отчеты**: HTML с сохранением графиков  
✔ **Кроссплатформенность**: Windows, macOS, Linux  
✔ **Оптимизация памяти**: работа с большими наборами данных  

## 🛠 Быстрый старт

1. Установите Python 3.8+:
```bash
python --version
```

2. Установите приложение:
```bash
pip install datavisual
```

3. Запустите:
```bash
datavisual
```

## 📚 Разделы документации

1. [[Установка](https://github.com/Aktden/utility/wiki/Installation.md)] - полное руководство по установке
2. [[Поддерживаемые графики](https://github.com/Aktden/utility/wiki/Graphs.md)] - все типы визуализаций
3. [[Архитектура](https://github.com/Aktden/utility/wiki/Development.md)] - Архитектура приложения


## 📊 Почему DataVisual?

| Особенность | DataVisual | Альтернативы |
|------------|------------|--------------|
| **Интерфейс** | Современный стиль | Устаревший UI |
| **Производительность** | Оптимизация больших данных | Медленная работа |
| **Отчеты** | Интерактивные HTML | Статичные изображения |
| **Установка** | 1 команда pip | Сложная настройка |

## 🌟 Пример кода

```python
from datavisual import Visualizer

# Создание визуализаций
visualizer = Visualizer("data.csv")
visualizer.add_histogram("age")
visualizer.add_scatter("income", "spending")
report = visualizer.generate_report()
```





---

