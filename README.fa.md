<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Papilio Neo4j">
  </picture>
  <h1>Papilio Neo4j</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

مدل‌سازی گره و رابطه، بررسی تغییرات ساختار و اجرای عملیات گراف به‌صورت همگام و ناهمگام.

برای مدل، رابطه و کوئری از یک مسیر همگام یا ناهمگام استفاده کنید. تعریف ویژگی‌های مدل به اتصال نیاز ندارد.

## نصب از کد محلی

پایتون >=3.11 · دستور را از ریشهٔ مخزن در یک محیط مجازی اجرا کنید.

```sh
python -m pip install .
```

## نمونه

```python
from papilio_neo4j import sync

class Book(sync.Node):
    title = sync.prop.Str(required=True)

book = Book(title="The Odyssey")
assert book.title == "The Odyssey"
```

## امکانات اختیاری

`dishka`, `spatial`

نمونهٔ نصب

```sh
python -m pip install ".[dishka]"
```

## بسته‌های مرتبط

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-neo4j/issues)
