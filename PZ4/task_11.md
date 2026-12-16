# Задание 11. Безопасность: NFR по OWASP Top 10 (2021)

| OWASP | Риск | NFR | Мера |
|-------|------|-----|------|
| A01 | Broken Access Control | NFR-03.1 | Ролевая модель (5 ролей); проверка прав на каждом эндпоинте |
| A02 | Cryptographic Failures | NFR-03.2 | HTTPS (TLS 1.2+); шифрование ПДн в БД (AES-256); хеширование паролей (bcrypt) |
| A03 | Injection | NFR-03.3 | ORM Django (параметризованные запросы); валидация GIFT-файлов |
| A04 | Insecure Design | NFR-03.4 | Угрозное моделирование; принцип наименьших привилегий |
| A05 | Security Misconfiguration | NFR-03.5 | Nginx: allow/deny по IP; отключение debug; минимальные права БД |
| A06 | Vulnerable Components | NFR-03.6 | Регулярное обновление зависимостей; Dependabot |
| A07 | Auth Failures | NFR-03.7 | JWT с коротким сроком жизни; rate limiting на логин |
| A08 | Data Integrity Failures | NFR-03.8 | Подпись JWT; проверка целостности GIFT |
| A09 | Logging Failures | NFR-03.9 | Журналирование с IP; централизованный сбор логов |
| A10 | SSRF | NFR-03.10 | Валидация URL; запрет внутренних запросов |