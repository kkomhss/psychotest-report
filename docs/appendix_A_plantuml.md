# Приложение А. Исходный код PlantUML (use case diagram)

```plantuml
@startuml
left to right direction
actor "Психолог" as Psycho
actor "HR-специалист" as HR
actor "Администратор" as Admin
actor "Респондент" as Resp
actor "Аудитор ПДн" as Audit

rectangle "ПсихоТест" {
  usecase "UC-01 Импорт GIFT" as UC01
  usecase "UC-02 Пройти тестирование" as UC02
  usecase "UC-03 Рассчитать результаты" as UC03
  usecase "UC-04 Построить аналитику" as UC04
  usecase "UC-05 Управление доступом по IP" as UC05
  usecase "UC-06 Аутентификация (JWT)" as UC06
  usecase "UC-07 Экспорт отчётов" as UC07

  Psycho --> UC01
  Psycho --> UC04
  Psycho --> UC07
  HR --> UC04
  HR --> UC07
  Admin --> UC05
  Resp --> UC02
  Audit --> UC05
  UC01 ..> UC06 : <<include>>
  UC02 ..> UC06 : <<include>>
  UC04 ..> UC06 : <<include>>
  UC07 ..> UC04 : <<extend>>
}
@enduml