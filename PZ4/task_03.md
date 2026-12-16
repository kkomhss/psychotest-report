# Задание 3. Сопоставление с ISO/IEC 25010

| Характеристика ISO 25010 | NFR | Метрика |
|--------------------------|-----|---------|
| Functional suitability | FR-01–FR-30 | Покрытие FR тестами ≥ 90% |
| Performance efficiency | NFR-01, NFR-05 | p95 ≤ 200 мс; 1000 одновременных пользователей |
| Compatibility | NFR-06 | Совместимость с Moodle GIFT; REST API |
| Usability | NFR-04 | SUS ≥ 75; ≤ 3 клика до первого вопроса |
| Reliability | NFR-02 | Доступность ≥ 99,5% |
| Security | NFR-03 | OWASP Top 10; JWT; IP-ограничения; шифрование |
| Maintainability | NFR-07 | Покрытие кода тестами ≥ 80%; документация |
| Portability | NFR-08 | Docker-контейнеризация; кроссплатформенность |