# Варианты использования

В данном разделе представлены варианты использования веб-приложения «Электронный пропуск», предназначенного для оформления и согласования заявок на выход учащихся за территорию гимназии-интерната.

## Диаграмма вариантов использования

Диаграмма отражает основных действующих лиц системы и доступные им варианты использования.

![Диаграмма вариантов использования](use-case-diagram.png)

## Описание вариантов использования

Сценарии вариантов использования представлены в отдельных файлах в папке [use-cases](use-cases/). Для каждого сценария указано действующее лицо и диапазон связанных функциональных требований.

| Идентификатор (сценарий) | Название | Основное действующее лицо | Функциональные требования |
|---|---|---|---|
| [UC-01](use-cases/uc-01.md) | Оформление заявки на выход учащегося | Родитель | [ФТ-1 … ФТ-11](../functional-requirements/requirements-by-use-case/UC-01.md) |
| [UC-02](use-cases/uc-02.md) | Отмена заявки на выход учащегося | Родитель | [ФТ-14 … ФТ-25](../functional-requirements/requirements-by-use-case/UC-02.md) |
| [UC-03](use-cases/uc-03.md) | Просмотр активных заявок | Родитель | [ФТ-26 … ФТ-30](../functional-requirements/requirements-by-use-case/UC-03.md) |
| [UC-04](use-cases/uc-04.md) | Просмотр электронного пропуска | Родитель | [ФТ-31 … ФТ-39](../functional-requirements/requirements-by-use-case/UC-04.md) |
| [UC-05](use-cases/uc-05.md) | Просмотр истории заявок | Родитель | [ФТ-40 … ФТ-45](../functional-requirements/requirements-by-use-case/UC-05.md) |
| [UC-06](use-cases/uc-06.md) | Просмотр заявок | Медицинский работник | [ФТ-46 … ФТ-57](../functional-requirements/requirements-by-use-case/UC-06.md) |
| [UC-07](use-cases/uc-07.md) | Проверка медицинских противопоказаний | Медицинский работник | [ФТ-58 … ФТ-66](../functional-requirements/requirements-by-use-case/UC-07.md) |
| [UC-08](use-cases/uc-08.md) | Просмотр заявок | Заместитель директора по воспитательной работе | [ФТ-67 … ФТ-79](../functional-requirements/requirements-by-use-case/UC-08.md) |
| [UC-09](use-cases/uc-09.md) | Рассмотрение заявки | Заместитель директора по воспитательной работе | [ФТ-80 … ФТ-92](../functional-requirements/requirements-by-use-case/UC-09.md) |
| [UC-10](use-cases/uc-10.md) | Просмотр текущих выходов учащихся | Заместитель директора по воспитательной работе | [ФТ-93 … ФТ-114](../functional-requirements/requirements-by-use-case/UC-10.md) |
| [UC-11](use-cases/uc-11.md) | Просмотр истории выходов | Заместитель директора по воспитательной работе | [ФТ-115 … ФТ-135](../functional-requirements/requirements-by-use-case/UC-11.md) |
| [UC-12](use-cases/uc-12.md) | Просмотр заявок | Воспитатель | [ФТ-136 … ФТ-166](../functional-requirements/requirements-by-use-case/UC-12.md) |
| [UC-13](use-cases/uc-13.md) | Финальное рассмотрение заявки | Воспитатель | [ФТ-169 … ФТ-179](../functional-requirements/requirements-by-use-case/UC-13.md) |
| [UC-14](use-cases/uc-14.md) | Просмотр текущих выходов учащихся | Воспитатель | [ФТ-180 … ФТ-196](../functional-requirements/requirements-by-use-case/UC-14.md) |
| [UC-15](use-cases/uc-15.md) | Просмотр истории выходов | Воспитатель | [ФТ-197 … ФТ-216](../functional-requirements/requirements-by-use-case/UC-15.md) |
| [UC-16](use-cases/uc-16.md) | Фиксация выхода учащегося | Охранник | [ФТ-217 … ФТ-232](../functional-requirements/requirements-by-use-case/UC-16.md) |
| [UC-17](use-cases/uc-17.md) | Фиксация возвращения учащегося | Охранник | [ФТ-233 … ФТ-243](../functional-requirements/requirements-by-use-case/UC-17.md) |

Одинаковые названия у разных вариантов использования (например, UC-06, UC-08 и UC-12 «Просмотр заявок») означают одну и ту же функцию для разных действующих лиц, поэтому при поиске ориентируйтесь на столбец «Основное действующее лицо».

Общие функциональные требования, которые применяются сразу к нескольким вариантам использования (уведомления, проверка актуальности решения, автоматические действия), описаны в файле [general-requirements.md](../functional-requirements/general-requirements.md).

Бизнес-правила, используемые в сценариях и требованиях: [business-rules.md](../business-rules/business-rules.md).
