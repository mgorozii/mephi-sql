# Проект «Анализ вакансий из HeadHunter»

Исследование базы данных вакансий HH.ru с использованием SQL. Основной код находится в Jupyter Notebook `main.ipynb`.

## Запуск

Для работы понадобится Python 3.11+ и [uv](https://docs.astral.sh/uv/).

```bash
# Установка зависимостей
uv sync

cp .env.example .env
# Заполните .env вашими данными для подключения к базе данных

# Запуск Jupyter Notebook
uv jupyter notebook
```