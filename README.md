# رادار الوظائف — تقرير يومي

صفحة تتابع وظائف مصر في خمس مجالات (تصميم جرافيك، تسويق إلكتروني، سيو، تصميم مواقع، سائقين)
وطلبات الفريلانسر العربية والأجنبية في نفس المجالات، بأولوية للسيو.

- الصفحة: https://nxeg.github.io/jobs-daily/
- تتحدث كل يوم: `data/report.json` هو مصدر البيانات الوحيد للصفحة.

## كيف تُبنى البيانات

- كل رابط في التقرير يُفتح ويتأكد أنه يعمل يوم النشر؛ أي رابط ميت يُحذف أو يُعلَّم «مقفول».
- الراتب ونوع الدوام منقولان من الإعلان نفسه. إن كان الرقم تقديرًا من موقع الوظائف (Jobstore مثلًا)
  فمكتوب بجانبه «تقدير الموقع». وإن لم يكن معلنًا فمكتوب «غير مذكور» بدون تخمين.
- الفلتر الأساسي: 15,000 جنيه شهريًا أو أكثر. الوظائف المعلنة بأقل من ذلك تُعرض بعلامة «تحت حد 15 ألف»
  بدل حذفها، لأن سوق السائقين تحديدًا نادرًا ما يعلن فوق هذا الرقم.
- الوظائف المكررة بين أكثر من مصدر تُدمج في سطر واحد مع ذكر المصدرين.

## بنية الملفات

```
index.html                  الصفحة (بحث، فلاتر، ترتيب، مفضلة في المتصفح)
data/report.json            تقرير اليوم: {date, generated_at, jobs[], freelance[]}
data/archive/index.json     فهرس اللقطات اليومية
data/archive/YYYY-MM-DD.json  نسخة كل يوم كما نُشرت
```

### حقول الوظيفة

`id, title, company, field, city, work_type (full|part|contract|freelance), remote,
salary {min,max,currency,source: ad|estimate|none,note}, posted, posted_text, source, url,
summary, tags, added, verified_at, status (open|closed), below_filter`

### حقول الفريلانس

`id, title, field, lang (ar|en), budget_text, budget_value, posted, posted_text,
source, url, summary, tags, added, verified_at, status`

## التشغيل محليًا

```bash
python3 -m http.server 8080
# ثم افتح http://localhost:8080
```
