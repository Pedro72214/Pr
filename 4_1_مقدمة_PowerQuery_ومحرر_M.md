# 📑 القسم 4.1: مقدمة إلى Power Query ومحرر M

**مقدمة أكاديمية من إعداد:** Manus AI
**التاريخ:** 9 نوفمبر 2025

---

### Power Query: محرك تحويل البيانات

**Power Query** هو محرك Power BI المخصص لاستخراج البيانات (Extract)، تحويلها (Transform)، وتحميلها (Load)، والمعروف اختصاراً بـ **ETL**. هو الأداة التي تسمح للمحلل بتنظيف البيانات، إعادة تشكيلها، ودمجها من مصادر متعددة قبل تحميلها إلى نموذج Power BI.

**أهمية Power Query:**
*   **جودة البيانات:** يضمن أن البيانات التي تدخل النموذج نظيفة ومتسقة، مما يمنع الأخطاء التحليلية.
*   **إعادة الاستخدام:** يتم تسجيل جميع خطوات التحويل في استعلام (Query) يمكن إعادة تشغيله تلقائيًا عند تحديث البيانات.
*   **المرونة:** يوفر واجهة رسومية سهلة الاستخدام (GUI) بالإضافة إلى لغة برمجة قوية (لغة M) للتحويلات المتقدمة.

### لغة M (Power Query Formula Language)

**لغة M** هي لغة وظيفية (Functional Language) تستخدم في محرر Power Query لتسجيل وتنفيذ خطوات التحويل. كل خطوة يتم تطبيقها في الواجهة الرسومية يتم ترجمتها تلقائيًا إلى سطر من كود M.

#### هيكل استعلام M (Let Expression)

تتبع استعلامات M هيكل `let` و `in` الأساسي:

```m
let
    // 1. المصدر (Source): الاتصال بمصدر البيانات
    Source = Csv.Document(File.Contents("C:\Data\Sales.csv"), [Delimiter=",", Columns=5, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    
    // 2. التحويلات (Transformations): تطبيق خطوات التنظيف
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"OrderDate", type date}, {"SalesAmount", type number}}),
    
    // 3. الخطوة الأخيرة (Result): تحديد النتيجة النهائية
    Result = #"Changed Type"
in
    Result
```

| المكون | الوصف |
| :--- | :--- |
| **`let`** | يبدأ كتلة التعبير، حيث يتم تعريف المتغيرات والخطوات. |
| **الخطوات** | كل خطوة تحويل يتم تسميتها وتخزين نتيجتها في متغير. |
| **`in`** | يحدد القيمة التي سيتم إرجاعها كنتيجة نهائية للاستعلام. |

### مفهوم Query Folding (طي الاستعلام)

**Query Folding** هي قدرة Power Query على ترجمة خطوات التحويل (M Code) إلى استعلام SQL أصلي وإرساله إلى مصدر البيانات (مثل SQL Server) ليتم تنفيذه هناك.

**الأهمية:**
*   **الأداء:** يتم تنفيذ عمليات التصفية والتجميع على مستوى قاعدة البيانات، مما يقلل بشكل كبير من حجم البيانات التي يتم نقلها عبر الشبكة إلى Power BI.
*   **الفعالية:** يزيد من كفاءة استخدام موارد قاعدة البيانات.

**ملاحظة:** لا تدعم جميع التحويلات Query Folding. التحويلات التي لا تدعمها (مثل إضافة عمود مخصص مع منطق معقد) يتم تنفيذها محليًا في Power BI، مما يؤدي إلى سحب جميع البيانات أولاً.

---
**المراجع:**
[1] Microsoft Power BI Documentation - Power Query Overview.
[2] Power BI Documentation - Power Query M Formula Language.
[3] Power BI Best Practices - Query Folding.
