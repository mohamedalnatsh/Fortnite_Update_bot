# بوت تتبّع تحديثات فورتنايت

<div dir="ltr">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

</div>

🌐 [English](README.md)

سكربت بايثون يعمل على جدولة GitHub Actions لمراقبة رقم بناء فورتنايت وإرسال إشعار تليجرام فور صدور نسخة جديدة أو بدء صيانة.

---

## نظرة عامة

الملف `.github/workflows/main.yml` يشغّل `tracker.py` كل ١٥ دقيقة على خادم GitHub مجاني. يقرأ السكربت رقم البناء الحالي من `fortnite-api.com/v2/aes` ويقارنه بالرقم المحفوظ في `last_status.txt`. وعند تغيّر البناء يرسل رسالة Markdown إلى تليجرام عبر Bot API، ثم يكتب الرقم الجديد في الملف، فلا يتكرر الإشعار في التشغيل التالي. التوكن ومعرّف المحادثة يأتيان من GitHub Secrets ولا يظهران في الكود.

## المميزات

- **فحص كل ١٥ دقيقة** عبر جدولة GitHub Actions، مع إمكانية تشغيل الفحص يدوياً بـ `workflow_dispatch`.
- **كشف التغيير دون إزعاج**: آخر بناء معروف يُحفظ في `last_status.txt` ويُقارن في كل تشغيل.
- **إشعار تليجرام** يحمل رقم البناء الجديد وإشارة إلى أن الخوادم في صيانة أو أن التحديث متاح للتحميل.
- **بلا سيرفر وبلا أسرار في الكود**: `TELEGRAM_BOT_TOKEN` و`TELEGRAM_CHAT_ID` تُقرأ من GitHub Secrets وقت التشغيل.
- **تعليقات عربية وإنجليزية** في السكربت وسير العمل.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| اللغة | Python 3 |
| طلبات HTTP | مكتبة `requests` |
| الجدولة | GitHub Actions (cron وتشغيل يدوي) |
| مصدر البيانات | [fortnite-api.com](https://fortnite-api.com) عبر `/v2/aes` |
| الإشعارات | Telegram Bot API |

## كيف يعمل

1. جدولة GitHub Actions تُطلق `tracker.py` كل ١٥ دقيقة على خادم جديد.
2. يطلب السكربت `https://fortnite-api.com/v2/aes` ويقرأ رقم البناء الحالي.
3. يقارن الرقم بالرقم المحفوظ في `last_status.txt`.
4. عند الاختلاف يرسل رسالة Markdown إلى تليجرام تحمل رقم البناء الجديد.
5. يكتب البناء الجديد في `last_status.txt`، ويثبّت سير العمل الملف لتبدأ منه الجولة التالية.

## التشغيل والإعداد

### ١. إنشاء بوت تليجرام

1. راسل **@BotFather** على تليجرام ونفّذ `/newbot`، ثم انسخ التوكن.
2. خذ معرّفك الرقمي من **@userinfobot** أو **@idbot**.
3. افتح بوتك واضغط **Start**، وإلا لن يستطيع مراسلتك.

### ٢. إضافة الأسرار

في المستودع: **Settings ← Secrets and variables ← Actions ← New repository secret**.

| السر | القيمة |
| :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | التوكن من BotFather |
| `TELEGRAM_CHAT_ID` | معرّف محادثتك الرقمي |

### ٣. السماح لسير العمل بحفظ الحالة

في **Settings ← Actions ← General ← Workflow permissions** اختر **Read and write permissions** ثم احفظ. بدون هذا لا يستطيع التشغيل تثبيت `last_status.txt` وستصلك نفس الرسالة كل ١٥ دقيقة.

### ٤. التشغيل

الجدولة تعمل من تلقاء نفسها. وللاختبار فوراً: **Actions ← Fortnite Update Tracker ← Run workflow**.

### تشغيل السكربت يدوياً

```bash
git clone https://github.com/mohamedalnatsh/Fortnite_Update_bot.git
cd Fortnite_Update_bot
pip install requests
export TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..."
python tracker.py
```

## ملاحظات

سير العمل المجدول يحتاج أن يبقى المستودع عاماً أو أن تتوفر دقائق Actions في حسابك؛ والنسخة المتفرّعة (fork) بأسرارها تعمل بالطريقة نفسها.

## هيكل المشروع

```text
Fortnite_Update_bot/
├── .github/
│   └── workflows/
│       └── main.yml      # الجدولة وتجهيز بايثون والأسرار وتثبيت الحالة
├── tracker.py            # يجلب البناء ويقارنه ويرسل إشعار تليجرام
├── last_status.txt       # آخر رقم بناء تم رصده (يكتبه سير العمل)
└── README.md
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
