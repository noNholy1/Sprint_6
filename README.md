# Яндекс Самокат — UI-автотесты

UI-автотесты учебного сервиса аренды самокатов [Яндекс Самокат](https://qa-scooter.praktikum-services.ru/) на Selenium с паттерном Page Object.

**Стек:** Python · pytest · Selenium WebDriver · Page Object Model · Allure

## Что проверяется

| Файл | Сценарии |
|---|---|
| `test_main_page.py` | раздел «Вопросы о важном»: каждый вопрос раскрывается и показывает правильный ответ (параметризованный тест) |
| `test_order_page.py` | позитивный сценарий оформления заказа со всеми полями |
| `test_logo_redirect.py` | логотип «Самокат» ведёт на главную, логотип «Яндекс» открывает Дзен в новой вкладке |

## Как устроен проект

```
locators/       локаторы главной страницы и страницы заказа
page_objects/   BasePage и классы страниц
tests/          тесты
conftest.py     фикстура браузера (Firefox, приватный режим, 1920×1080)
data.py         тестовые данные и ожидаемые ответы
```

## Запуск

```bash
pip install -r requirements.txt
pytest tests --alluredir=allure_results
allure serve allure_results
```

Нужен установленный Firefox.

---

Учебный проект курса «Инженер по тестированию» Яндекс Практикума, 2026.
