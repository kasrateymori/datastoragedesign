# فعالیت کلاسی فصل ۷
## Task Manager – Data Storage Design

### هدف
در این طراحی، اطلاعات سیستم بر اساس نوع، اهمیت و نحوه استفاده دسته‌بندی می‌شوند.

---

## Data Classification

### A. Structured Data
اطلاعات دارای ساختار مشخص که در جداول ذخیره می‌شوند.

نمونه:
- User Information
- Project Information
- Task Details
- Task Status

**Storage: PostgreSQL**

### B. Temporary Data
اطلاعاتی که برای مدت محدود مورد استفاده قرار می‌گیرند.

نمونه:
- Login Sessions
- Temporary Search Results
- Frequently Accessed Data

**Storage: Redis**

### C. File Data
اطلاعاتی که به صورت فایل نگهداری می‌شوند.

نمونه:
- Project Images
- PDF Documents
- Task Attachments

**Storage: Object Storage**

---

## Storage Distribution

```mermaid
flowchart LR
    A[All Application Data] --> B[Data Classification]
    B --> C[Structured]
    B --> D[Temporary]
    B --> E[Files]
    C --> F[PostgreSQL]
    D --> G[Redis]
    E --> H[Object Storage]
```

## Storage Comparison

| ویژگی | PostgreSQL | Redis | Object Storage |
|---|---|---|---|
| داده دائمی | بله | به‌تنهایی خیر | بله |
| داده موقت | امکان‌پذیر | بله | کاربرد اصلی نیست |
| فایل حجیم | مناسب نیست | مناسب نیست | بله |
| روابط بین داده‌ها | بله | محدود | خیر |

## نتیجه‌گیری

دسته‌بندی داده‌ها پیش از انتخاب فناوری ذخیره‌سازی اهمیت زیادی دارد. در این معماری هر نوع اطلاعات در مناسب‌ترین بخش نگهداری می‌شود تا مدیریت و دسترسی به آن ساده‌تر باشد.
