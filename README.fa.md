<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Neo4j">
  </picture>
  <h1>Papilio Neo4j</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/papilio-neo4j/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-neo4j?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-neo4j/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-neo4j/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

مدل‌سازی گره و رابطه، بررسی تغییرات ساختار و اجرای عملیات گراف به‌صورت همگام و ناهمگام.

برای مدل، رابطه و کوئری از یک مسیر همگام یا ناهمگام استفاده کنید. تعریف ویژگی‌های مدل به اتصال نیاز ندارد.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-neo4j
```

</div>

## نمونهٔ استفاده

یک ویژگی اجباری تعریف و یک کتاب در حافظه ایجاد کنید. ذخیرهٔ گره و جست‌وجوی رابطه به اتصال Neo4j نیاز دارد.

<div dir="ltr">

```python
from papilio_neo4j import sync

class Book(sync.Node):
    title = sync.prop.Str(required=True)

book = Book(title="The Odyssey")
assert book.title == "The Odyssey"
```

</div>

## امکانات اختیاری

`dishka`, `spatial`

<div dir="ltr">

```sh
python -m pip install "papilio-neo4j[dishka]"
```

</div>

## راهنماهای کاربردی

- [Import edges in batches](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-batch.md)
- [Optional Dishka connection providers](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-dishka.md)
- [Neo4j properties](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-properties.md)
- [Paths, projections, and streaming](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-queries.md)
- [Review the schema before deployment](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-schema.md)

## بسته‌های مرتبط

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-neo4j/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-neo4j/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-neo4j/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-neo4j/blob/main/SECURITY.md)

</div>
