# Функциональные требования

В разделе собраны функциональные требования (ФТ) к веб-приложению «Электронный пропуск». Требования описывают, что именно система должна делать в каждом варианте использования.

## Как устроен раздел

| Документ | Содержание |
|---|---|
| [requirements-by-use-case](requirements-by-use-case/) | Требования к каждому варианту использования (один файл на один UC) с таблицей трассировки «ФТ → шаг UC» |
| [general-requirements.md](general-requirements.md) | Общие требования, которые применяются сразу к нескольким вариантам использования |

Нумерация ФТ сквозная по всему проекту (ФТ-1 … ФТ-249): номер не повторяется ни в одном из файлов, поэтому ссылка вида «ФТ-12» однозначна.

## Требования по вариантам использования

| UC | Название | Действующее лицо | Требования | Файл |
|---|---|---|---|---|
| [UC-01](../user-requirements/use-cases/uc-01.md) | Оформление заявки на выход учащегося | Родитель | ФТ-1 … ФТ-11 | [UC-01.md](requirements-by-use-case/UC-01.md) |
| [UC-02](../user-requirements/use-cases/uc-02.md) | Отмена заявки на выход учащегося | Родитель | ФТ-14 … ФТ-25 | [UC-02.md](requirements-by-use-case/UC-02.md) |
| [UC-03](../user-requirements/use-cases/uc-03.md) | Просмотр активных заявок | Родитель | ФТ-26 … ФТ-30 | [UC-03.md](requirements-by-use-case/UC-03.md) |
| [UC-04](../user-requirements/use-cases/uc-04.md) | Просмотр электронного пропуска | Родитель | ФТ-31 … ФТ-39 | [UC-04.md](requirements-by-use-case/UC-04.md) |
| [UC-05](../user-requirements/use-cases/uc-05.md) | Просмотр истории заявок | Родитель | ФТ-40 … ФТ-45 | [UC-05.md](requirements-by-use-case/UC-05.md) |
| [UC-06](../user-requirements/use-cases/uc-06.md) | Просмотр заявок | Медицинский работник | ФТ-46 … ФТ-57 | [UC-06.md](requirements-by-use-case/UC-06.md) |
| [UC-07](../user-requirements/use-cases/uc-07.md) | Проверка медицинских противопоказаний | Медицинский работник | ФТ-58 … ФТ-66 | [UC-07.md](requirements-by-use-case/UC-07.md) |
| [UC-08](../user-requirements/use-cases/uc-08.md) | Просмотр заявок | Заместитель директора по воспитательной работе | ФТ-67 … ФТ-79 | [UC-08.md](requirements-by-use-case/UC-08.md) |
| [UC-09](../user-requirements/use-cases/uc-09.md) | Рассмотрение заявки | Заместитель директора по воспитательной работе | ФТ-80 … ФТ-92 | [UC-09.md](requirements-by-use-case/UC-09.md) |
| [UC-10](../user-requirements/use-cases/uc-10.md) | Просмотр текущих выходов учащихся | Заместитель директора по воспитательной работе | ФТ-93 … ФТ-114 | [UC-10.md](requirements-by-use-case/UC-10.md) |
| [UC-11](../user-requirements/use-cases/uc-11.md) | Просмотр истории выходов | Заместитель директора по воспитательной работе | ФТ-115 … ФТ-135 | [UC-11.md](requirements-by-use-case/UC-11.md) |
| [UC-12](../user-requirements/use-cases/uc-12.md) | Просмотр заявок | Воспитатель | ФТ-136 … ФТ-166 | [UC-12.md](requirements-by-use-case/UC-12.md) |
| [UC-13](../user-requirements/use-cases/uc-13.md) | Финальное рассмотрение заявки | Воспитатель | ФТ-169 … ФТ-179 | [UC-13.md](requirements-by-use-case/UC-13.md) |
| [UC-14](../user-requirements/use-cases/uc-14.md) | Просмотр текущих выходов учащихся | Воспитатель | ФТ-180 … ФТ-196 | [UC-14.md](requirements-by-use-case/UC-14.md) |
| [UC-15](../user-requirements/use-cases/uc-15.md) | Просмотр истории выходов | Воспитатель | ФТ-197 … ФТ-216 | [UC-15.md](requirements-by-use-case/UC-15.md) |
| [UC-16](../user-requirements/use-cases/uc-16.md) | Фиксация выхода учащегося | Охранник | ФТ-217 … ФТ-232 | [UC-16.md](requirements-by-use-case/UC-16.md) |
| [UC-17](../user-requirements/use-cases/uc-17.md) | Фиксация возвращения учащегося | Охранник | ФТ-233 … ФТ-243 | [UC-17.md](requirements-by-use-case/UC-17.md) |

## Общие требования

| Требования | Содержание | Применяются к |
|---|---|---|
| ФТ-12, ФТ-13 | Повторная попытка отправки уведомления, фиксация ошибки и уведомление администратора | Все уведомления системы (UC-01, UC-07, UC-09, UC-13, UC-16, UC-17) |
| ФТ-167, ФТ-168 | Проверка актуальности заявки при сохранении решения | UC-07, UC-09, UC-13 |
| ФТ-244 … ФТ-249 | Автоматические действия системы: смена статуса по окончании периода выхода (БП-05) и напоминания сотрудникам (БП-08) | Не привязаны к одному UC |

Подробный текст: [general-requirements.md](general-requirements.md).

## Связанные документы

- [Варианты использования](../user-requirements/README.md): сценарии, из которых вытекают требования.
- [Бизнес-правила](../business-rules/business-rules.md): правила, на которые ссылаются требования (БП-01 … БП-10).
- [Нефункциональные требования](../non-functional-requirements/non-functional-requirements.md).
