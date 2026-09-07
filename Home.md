# Проект по дисциплине «Технологии и методы программирования»

**Учебная группа:** 251-354  
**Репозиторий:** [https://github.com/bivaka96/TIMP-2026](https://github.com/bivaka96/TIMP-2026)  

---

## Состав команды

| Участник | Роль | Задачи |
|:---|:---|:---|
| **Прахов Ярослав** | Team Lead | Архитектура, Docker, Git, Wiki |


---

## Вариант задания (Вариант 25)

| Алгоритм | Реализация |
|:---|:---|
| **AES-128-CBC** | Симметричное шифрование/дешифрование (OpenSSL EVP) |
| **SHA-384** | Хеширование (Qt QCryptographicHash) |
| **Метод хорд** | Решение f(x) = x³ − x − 2 = 0 |
| **Стеганография** | LSB внедрение текста в PNG (QImage) |

---

## Структура проекта

```
TIMP_2026/
├── EchoServer/    — Qt TCP-сервер (порт 33333)
├── Client/        — Qt Widgets GUI клиент
├── UnitTests/     — Модульные тесты (QtTest)
├── DataBase/      — Демо работы с SQLite
├── Singleton/     — Примеры паттерна Singleton
├── docs/diagrams/ — UML диаграммы (PlantUML)
├── Dockerfile
└── docker-compose.yml
```

---

## UML Диаграммы

### Class Diagram (Диаграмма классов)
![Class Diagram](https://github.com/bivaka96/TIMP-2026/blob/main/Docs/diagrams/classdiagram.png)

### Use Case (Диаграмма вариантов использования)
![Use Case Diagram](https://github.com/bivaka96/TIMP-2026/blob/main/Docs/diagrams/usecase.png)
