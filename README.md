<div dir="rtl">

# 🌱 أنين الشتلة | Seedling's Moan

**نظام ذكاء اصطناعي يكشف عطش الشتلات من أصواتها قبل أن تذبل.**

مشروع تخرج — بكالوريوس علوم الحاسب، جامعة المعرفة (2026)
مشارك في **برنامج تحدي الابتكار الجامعي – النسخة الثانية 2026** (مسارا التشجير وشح المياه)، ومتأهل للمرحلة التطويرية.

---

## 📌 المشكلة

تُروى شتلات التشجير عادةً بجداول ثابتة أو بالتقدير، فتُهدر المياه أحيانًا وتعطش الشتلة أحيانًا أخرى. ولا تظهر علامات العطش إلا بعد الذبول، حين يكون التدخل متأخرًا.

## 💡 الفكرة

أثبتت دراسة نُشرت في مجلة **Cell** عام 2023 أن النباتات تُصدر أصواتًا فوق صوتية عند تعرضها للإجهاد، وأن نماذج تعلّم الآلة تستطيع تحديد حالتها من هذه الأصوات وحدها.
اقتصرت تلك الدراسة على نباتات مثل الطماطم والتبغ، ويطبّق مشروعنا الفكرة لأول مرة على **نباتات سعودية محلية** تُستخدم في مشاريع التشجير:

- **السدر**
- **السمر**
- **الغاف**

## ⚙️ كيف يعمل النظام؟

![الرسم التوضيحي للنظام](docs/system-illustration.jpg)

1. **التسجيل:** ميكروفون فوق صوتي يلتقط أصوات الشتلة، مع حساس لقياس رطوبة التربة.
2. **المعالجة:** تنقية الإشارة الصوتية واستخراج خصائصها.
3. **التصنيف:** نموذج تعلّم آلة يصنّف حالة الشتلة إلى ثلاث حالات: مرتوية (Well-watered) / تحت المراقبة (Watch) / إجهاد مائي (Water-stressed).
4. **التنبيه:** لوحة تحكم تعرض حالة كل شتلة وتنبّه عند حاجتها للري فقط.

## 🧪 منهجية جمع البيانات

يجمع الفريق البيانات بنفسه عبر **تجربة محكومة**:

| المجموعة | المعاملة |
|---|---|
| المجموعة الضابطة | تُروى بانتظام |
| المجموعة التجريبية | يُوقف ريّها تدريجيًا |

تُسجَّل أصوات الشتلات بميكروفون فوق صوتي مع قياس رطوبة التربة، ثم تُدرَّب النماذج وتُقارَن نتائجها بالبيانات المفتوحة للدراسة الأصلية.

> 📁 **ملاحظة عن البيانات:** لن تُرفع التسجيلات الصوتية على GitHub بسبب حجمها الكبير، وستُحفظ على Google Drive ويُضاف رابطها هنا عند بدء جمع البيانات.

## 🖥️ النموذج الأولي (تصميم رقمي)

لوحة تحكم ويب تفاعلية مصممة على Figma.

> ⚠️ القيم المعروضة في الشاشات **بيانات توضيحية** لأغراض النموذج الأولي، وليست نتائج تجريبية.

### نظرة عامة
![نظرة عامة](screenshots/01-overview.png)

### تفاصيل الشتلة
![تفاصيل الشتلة](screenshots/02-seedling-details.png)

### التنبيهات
![التنبيهات](screenshots/03-alerts.png)

🔗 **النموذج التفاعلي على Figma:** [فتح الملف](https://www.figma.com/design/CCZku2EEyGAlXSueTjl5yx)

## 🌍 الأثر المتوقع

- رفع نسبة بقاء الشتلات في مشاريع التشجير.
- تقليل استهلاك مياه الري، بريّ الشتلة عند حاجتها فقط.
- إسهام علمي جديد حول سلوك النباتات الصحراوية تحت الإجهاد المائي.
- التوافق مع **مبادرة السعودية الخضراء** و**رؤية السعودية 2030**.

## 🗺️ خارطة الطريق

- [x] الفكرة والرسم التوضيحي للنظام
- [x] النموذج الأولي (تصميم رقمي للوحة التحكم)
- [ ] تجهيز التجربة المحكومة وجمع البيانات
- [ ] تدريب نماذج التصنيف ومقارنتها بالدراسة الأصلية
- [ ] بناء لوحة التحكم الفعلية (نموذج وظيفي)
- [ ] التجربة الميدانية في مشاتل التشجير

## 👩‍💻 الفريق

| الاسم | الدور |
|---|---|
| **Seba Tabash** | قائدة الفريق · جمع البيانات ومعالجة الإشارات ولوحة التحكم · الملكية الفكرية وريادة الأعمال |
| **Razan Bahadi** | معالجة الإشارات وبناء النموذج |
| **Hussah Alammari** | تجهيز التجربة والتجربة الأولية وإدارة البيانات |
| **Sarah Alotaibi** | إدارة البيانات ولوحة التحكم |

**المشرف الأكاديمي:** Dr. Mohammed Mahdi Al Gabri

## 📚 المرجع

Khait, I., Lewin-Epstein, O., Sharon, R., et al. (2023). *Sounds emitted by plants under stress are airborne and informative.* **Cell**, 186(7), 1328–1336.

</div>

---

## English Summary

**Seedling's Moan** is an AI system that detects thirst in seedlings from the ultrasonic sounds they emit, before visible wilting appears. Building on Khait et al. (Cell, 2023), which studied tomato and tobacco, the project applies the approach for the first time to native Saudi afforestation species (Sidr, Samar, Ghaf). The team collects its own data through a controlled experiment (regularly watered control group vs. a gradually water-stressed treatment group), records ultrasonic sounds alongside soil moisture, and trains models to classify each seedling into one of three states: well-watered, watch, or water-stressed. Audio recordings are kept on Google Drive rather than GitHub because of their size. The goal is to irrigate only when needed, improving seedling survival and reducing water use.

Graduation project, B.Sc. Computer Science, AlMaarefa University (2026). Participating in the University Innovation Challenge 2026.
