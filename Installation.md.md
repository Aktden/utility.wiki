# Установка DataVisual

## 📋 Системные требования
- **Операционная система**: Windows 10/11, macOS 10.15+, Linux (Ubuntu 20.04+)
- **Python**: версия 3.8 или новее
- **Память**: минимум 4 ГБ ОЗУ (рекомендуется 8 ГБ для больших датасетов)
- **Место на диске**: 500 МБ свободного пространства

## 🛠️ 1. Установка Python

Проверьте наличие Python:

```bash
python --version
# или
python3 --version
```

Если Python не установлен:
1. Скачайте установщик с [официального сайта](https://www.python.org/downloads/)
2. При установке отметьте галочку "Add Python to PATH"

## 🔧 2. Установка приложения

### Способ 1: Через pip (рекомендуется)

```bash
pip install datavisual
```

### Способ 2: Из исходного кода

```bash
# Клонируйте репозиторий
git clone https://github.com/Aktden/DataVisual.git

# Перейдите в папку проекта
cd DataVisual

# Установите зависимости
pip install -r requirements.txt
```

## 🚀 3. Запуск приложения

После установки:

```bash
datavisual
```

Или при установке из исходников:

```bash
python datavisual.py
```

## 🌐 4. Запуск в виртуальном окружении (рекомендуется)

Создайте и активируйте виртуальное окружение:

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

Затем установите зависимости и запустите приложение.

## 🔍 Проверка установки

```bash
datavisual --version
```

## ⚠️ Решение проблем

### Проблема: Ошибки зависимостей
```bash
pip install --upgrade PySide6 pandas numpy matplotlib
```

### Проблема: Приложение не запускается
Попробуйте явно указать Python:
```bash
python -m datavisual
```

### Проблема: Нет графического интерфейса
Убедитесь, что у вас установлены:
- Для Linux: `libxcb-xinerama0`
- Для Windows: Visual C++ Redistributable

## 📦 Дополнительные возможности

### Сборка в исполняемый файл (Windows)
```bash
pip install pyinstaller
pyinstaller --onefile --windowed datavisual.py
```

### Обновление приложения
```bash
pip install --upgrade datavisual
```
