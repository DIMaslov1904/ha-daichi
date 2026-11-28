
# Форк Daichi Comfort Cloud для Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/release/warpreality/daichi-ha.svg?style=flat-square)](https://github.com/warpreality/daichi-ha/releases)

Интеграция Home Assistant для управления кондиционерами Daichi через API Comfort Cloud.

## ✅ Возможности

- 🌡️ **Управление температурой** (16–30 °C)
- ❄️ **Режимы работы**: охлаждение, обогрев, вентиляция, осушение, авто
- 💨 **Скорость вентилятора**: авто, 1–5
- 🔄 **Пресеты**: eco, turbo, sleep, comfort sleep
- 🎯 **Режимы качания**: вертикальное, горизонтальное, 3D
- 📊 **Датчики**: температура в помещении, температура на улице, влажность
- 🔄 Автоматическое обновление состояния каждые 60 секунд

## 📦 Установка

### Через Marketplace (рекомендуется)
1. Перейдите в Marketplace
2. Нажмите ⋮ → Пользовательские репозитории
3. Добавьте репозиторий:
   - URL: `https://github.com/DIMaslov1904/ha-daichi`
4. Найдите «Daichi Comfort Cloud» и нажмите «Install»
5. Перезапустите Home Assistant

### Ручная установка

```bash
# Скопируйте custom_components/daichi в ваш Home Assistant
cp -r custom_components/daichi /config/custom_components/
```

Перезапустите Home Assistant.

## ⚙️ Настройка

1. Перейдите в **Settings** → **Devices & Services**
2. Нажмите **Add integration**
3. Найдите **Daichi Comfort Cloud**
4. Введите учётные данные:
   - **Email**: электронная почта, используемая для Daichi Comfort Cloud
   - **Password**: ваш пароль

## 🎮 Поддерживаемые устройства

Работает со всеми кондиционерами Daichi/Midea, подключёнными к Comfort Cloud:
- Серия Midea Breezeless
- И другие модели, поддерживаемые Daichi Cloud

## 📋 Поддерживаемые функции

| Функция | Статус |
|---------|--------|
| Включение/выключение | ✅ |
| Установка температуры | ✅ |
| Режим охлаждения | ✅ |
| Режим обогрева | ✅ |
| Режим вентиляции | ✅ |
| Режим осушения | ✅ |
| Автоматический режим | ✅ |
| Скорость вентилятора (авто, 1–5) | ✅ |
| Режим Eco | ✅ |
| Режим Turbo | ✅ |
| Режим Sleep | ✅ |
| Вертикальное качание | ✅ |
| Горизонтальное качание | ✅ |
| 3D-качание | ✅ |
| Датчик температуры | ✅ |
| Датчик влажности | ✅ |

## 🔧 Отладка

Чтобы включить подробное логирование, добавьте в `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.daichi: debug
```

## 📁 Структура проекта

```
custom_components/
  daichi/
    __init__.py          # Настройка интеграции
    manifest.json        # Метаданные
    config_flow.py       # Поток настройки через UI
    const.py             # Константы и Function IDs
    api.py               # Клиент API
    coordinator.py       # Координатор обновления данных
    climate.py           # Климатическая сущность
    sensor.py            # Датчики
    exceptions.py        # Исключения
    translations/        # Переводы
```

## 📖 Документация API

Полный список Function IDs для управления устройством см. в [FUNCTION_IDS.md](FUNCTION_IDS.md).


## 📄 Лицензия

MIT License — см. [LICENSE](LICENSE)

## 🤝 Поддержка

Если возникли проблемы:

1. Включите отладочное логирование
2. Проверьте [Issues](https://github.com/warpreality/daichi-ha/issues)
3. Создайте новый issue с описанием проблемы и логами
```