```markdown
# Приложение Б. Пакет для GitLab, README и команды коммита

## Черновик README.md

```markdown
# ПсихоТест — веб-ориентированная система психологического тестирования

## Технологии
- Backend: Python 3.13, Django 5 + DRF
- БД: PostgreSQL 16
- Frontend: React 18, Chart.js
- Формат тестов: GIFT (Moodle)
- Конфигурация: JSON
- Безопасность: JWT, IP-ограничения (Nginx), журналирование
- Инфраструктура: Docker, docker-compose

## Запуск
docker-compose up --build

## Документация
- SRS.md — спецификация требований
- RTM.md — матрица трассируемости
- AHP_Result.md — обоснование стека
- GIFT_пример.gift — пример теста

## Тесты
pytest --cov=app