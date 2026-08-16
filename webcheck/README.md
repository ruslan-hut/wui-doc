# Інтеграція WebCheck OLE/COM

Довідник методів драйвера ПРРО WebCheck (ВебЧек), які викликає цей проєкт.
Документація постачальника є джерелом істини щодо API; ці файли описують,
**як саме ми його викликаємо**, форми XML, що працюють на практиці, та
особливості, виявлені нами в реальній роботі (і про які не згадує посібник
постачальника).

> Посібник постачальника:
> <https://docs.google.com/document/d/1R_N88MyLI3ZdzSotrsutgXOCCIkFDgAZ-rB9BVGgBh0/>
> (локальна копія: [`webcheck-official-documentation.md`](webcheck-official-documentation.md))

## Зміст

### Transport та загальне

- [Transport](transport.md) — VBScript-воркер, двокрокова схема, кодування, hex
- [Особливості](quirks.md) — неочевидна поведінка, відсутня в документації постачальника
- [Карта вихідного коду](code-map.md) — де в репозиторії розташована кожна частина
- [Офіційна документація постачальника](webcheck-official-documentation.md) — повна інструкція програміста ВебЧек (2021-2026)

### Методи

- [`GetCheck`](get-check.md) — візуалізація чека (рядки)
- [`GetCheckCloudurl`](get-check-cloudurl.md) — авторитетне посилання на чек
- [`SendMessage`](send-message.md) — надсилання Viber/SMS + запит балансу
- [`GetSetingsRRO`](get-settings-rro.md) — інформація про ліцензію
- [`ReportX` / `ReportZ` / `GetPeriodReport`](reports.md) — фіскальні звіти
- [`AddOperator`](add-operator.md) — реєстрація/оновлення оператора
- [`FiscalReceipt` / `OpenShift` / `CashInOut` / `GetCurrentStatus`](sales.md) — продажі, повернення, зміна та готівка

## Підтримка цієї документації

Коли сигнатура методу або атрибут змінюються на боці постачальника:

1. Оновіть білдер вхідних даних у `pkg/olexml/olexml.go`.
2. Оновіть парсер у `internal/service/ole_windows.go`.
3. Додайте гілку команди воркера у вбудований `oleWorkerVBS`, якщо метод
   новий.
4. Оновіть відповідний файл у цьому каталозі.
5. Якщо з'явилася нова прихована особливість, додайте її до [`quirks.md`](quirks.md).
