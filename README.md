# أدوات عربية للبيانات والتقارير · Arabic DevTools

مشروعات مفتوحة المصدر بتحل مشاكل حقيقية في الشغل العربي: أرقام عربية في الفواتير، ملفات إكسل فوضوية، تواريخ مكتوبة بألف طريقة، تقارير إنجليزية في سوق عربي، ومتجر بيبدأ من الصفر كل مرة.

كل أداة مكتوبة من الصفر، وباختبارات تلقائية، وبرخصة MIT.

## المشروعات

| المشروع | الوصف | التثبيت |
|---|---|---|
| [arabic-numbers](https://github.com/mostafaalfayed/arabic-numbers) | تفقيط المبالغ بالعربية (جنيه، ريال، درهم، دينار، دولار) وتحويل الأرقام بين العربية والغربية | `pip install git+https://github.com/mostafaalfayed/arabic-numbers.git` |
| [arabic-excel-cleaner](https://github.com/mostafaalfayed/arabic-excel-cleaner) | تنظيف ملفات إكسل العربية: أرقام عربية، تشكيل، همزات، مسافات، صفوف مكررة، مع تقرير بكل تغيير | `pip install git+https://github.com/mostafaalfayed/arabic-excel-cleaner.git` |
| [arabic-date-tools](https://github.com/mostafaalfayed/arabic-date-tools) | تحليل التواريخ العربية («٢٢ ديسمبر ٢٠٢٦»، «قبل ٣ أيام»، «١ رمضان ١٤٤٧ هـ») والتحويل هجري/ميلادي | `pip install git+https://github.com/mostafaalfayed/arabic-date-tools.git` |
| [arabic-report](https://github.com/mostafaalfayed/arabic-report) | تقرير HTML عربي كامل من ملف CSV، صفحة واحدة تعمل بدون إنترنت | `pip install git+https://github.com/mostafaalfayed/arabic-report.git` |
| [arabic-store-api](https://github.com/mostafaalfayed/arabic-store-api) | واجهة برمجية لمتجر: منتجات وتصنيفات وطلبات ومخزون، برسائل عربية، بدون أي مكتبة | `git clone` ثم `npm start` |
| [arabic-phone-tools](https://github.com/mostafaalfayed/arabic-phone-tools) | أرقام التليفون العربية: توحيد الصيغة، تحقق، كشف المشغل، 17 دولة | `pip install git+https://github.com/mostafaalfayed/arabic-phone-tools.git` |
| [arabic-name-parser](https://github.com/mostafaalfayed/arabic-name-parser) | تحليل الأسماء العربية: أول وأب وعائلة، ألقاب وأسماء مركبة، ومفتاح لمنع التكرار | `pip install git+https://github.com/mostafaalfayed/arabic-name-parser.git` |
| [arabic-invoice-totals](https://github.com/mostafaalfayed/arabic-invoice-totals) | فحص إجماليات الفواتير: إعادة حساب البنود والخصم والضريبة والإجمالي ومقارنتها بالمكتوب | `pip install git+https://github.com/mostafaalfayed/arabic-invoice-totals.git` |
| [arabic-slug](https://github.com/mostafaalfayed/arabic-slug) | روابط عربية قابلة للقراءة من العناوين، عربية أو لاتينية | `pip install git+https://github.com/mostafaalfayed/arabic-slug.git` |
| [arabic-catalog-cleaner](https://github.com/mostafaalfayed/arabic-catalog-cleaner) | تنظيف كتالوج منتجات عربي: أسعار وتوفر وتكرار، مع CSV للاستيراد ونص واتساب | `pip install git+https://github.com/mostafaalfayed/arabic-catalog-cleaner.git` |
| [arabic-search](https://github.com/mostafaalfayed/arabic-search) | بحث عربي: توحيد نصوص وتقطيع وفهرس بترتيب بالصلة يتحمل الأخطاء الكتابية | `pip install git+https://github.com/mostafaalfayed/arabic-search.git` |
| [arabic-hijri-ics](https://github.com/mostafaalfayed/arabic-hijri-ics) | تقويم هجري: يولّد ملف .ics بالمناسبات الهجرية يفتح في جوجل كالندر وآوتلوك، مع إزاحة يوم لرؤية الهلال | `pip install git+https://github.com/mostafaalfayed/arabic-hijri-ics.git` |
| [arabic-ocr-receipt](https://github.com/mostafaalfayed/arabic-ocr-receipt) | قراءة فاتورة من نص OCR عربي: تنظيف الحروف المفصولة والأرقام، واستخراج المتجر والتاريخ والإجمالي والبنود كـ JSON | `pip install git+https://github.com/mostafaalfayed/arabic-ocr-receipt.git` |
| [arabic-address-parser](https://github.com/mostafaalfayed/arabic-address-parser) | تفكيك العنوان العربي الحر لحقول: شارع ومبنى ودور وشقة وحي ومدينة ومحافظة، مع مفتاح موحّد لمنع التكرار | `pip install git+https://github.com/mostafaalfayed/arabic-address-parser.git` |
| [arabic-bank-statement](https://github.com/mostafaalfayed/arabic-bank-statement) | توحيد كشوف الحساب البنكية العربية في جدول واحد: تاريخ وبيان ومدين ودائن ورصيد، مع فحص الرصيد لكشف الصفوف الناقصة | `pip install git+https://github.com/mostafaalfayed/arabic-bank-statement.git` |
| [arabic-meeting-notes](https://github.com/mostafaalfayed/arabic-meeting-notes) | تنظيم نص اجتماع عربي: قرارات ومهام، مين المسؤول، وموعد نهائي محسوب بالتاريخ | `pip install git+https://github.com/mostafaalfayed/arabic-meeting-notes.git` |

## لماذا هذه الأدوات

- **بدون اعتماديات** إلا لو لازم: أربعة عشر من الستة عشر تعمل بمكتبة اللغة القياسية وحدها.
- **الاختبارات أولًا**: 414 اختبار تلقائي بين المشروعات الستة عشر، وكل اختبار بيشتغل بأمر واحد.
- **عربي حقيقي**: أرقام عربية، اتجاه من اليمين لليسار، شهور مصرية وشامية، عملات عربية، ورسائل خطأ بالعربي.

## نحتاج حالة مشابهة في شغلك؟

بنعمل خدمات زي دي للشركات والأفراد: تنظيف وتوحيد بيانات، أتمتة تقارير إكسل، تحويل ملفات إلى بيانات، واجهات برمجية، وأدوات مخصصة.

تواصل معنا على Fiverr: https://www.fiverr.com/mostafafayed

## الرخصة

كل المشروعات تحت رخصة MIT.
