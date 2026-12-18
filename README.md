# 🚁 مخطّط رشّ المسيّرات الزراعية والجرعات | Drone Agri-Spray & Dosage Planner

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open-22d3ee?style=for-the-badge)](https://murtaza-omr.github.io/drone-agri-spray-planner/)
[![Stars](https://img.shields.io/github/stars/Murtaza-omr/drone-agri-spray-planner?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/drone-agri-spray-planner)

**المبرمج مرتضى · Programmer Mortada**

## بالعربي
مخطّط هندسي حقيقي لمهام رشّ المسيّرات الزراعية من أرقام حقلك وطائرتك الفعلية: معدل الرش (لتر/هكتار) والسرعة وعرض الرش والتداخل تعطي التدفق الكلي المطلوب `Flow = Rate × Speed × Spacing ÷ 600`، وقدرة الفوهات عند ضغط التشغيل (تتناسب مع جذر الضغط)، وحمولات الخزان بجدول منتج/ماء لكل حمولة، وخطوط رش ذهاب وإياب على خريطة حقل متحركة، ووقت مهمة كامل (رش + انعطافات + تعبئة/بطارية)، ودرجة أمان انجراف شفافة الخصومات من الريح والارتفاع وحجم القطرة والحرارة والرطوبة مع حكم Go/Caution/No-Go، ومعايرة كأس حقيقية (Catch Test) تحسب معدلك الفعلي والسرعة أو الضغط المصححين، وتكلفة لكل هكتار ومقارنة بالرش الأرضي، وحفظ خطط وتصدير CSV/JSON. لوحة تحكم بارزة بـ8 مؤشرات حية ورسم تدفق مقابل سرعة — كلها محلياً في المتصفح، ثنائية اللغة عربي RTL / إنجليزي، مع مساعد صابونة AI.

> صدق النموذج: حسابات معدل وتدفق ووقت قياسية من مدخلاتك؛ التوزيع الفعلي يتأثر بنمط الفوهة ودوار الطائرة والتضاريس والريح المتغيرة. هذا مخطط هندسي لا إذن رش: ملصق المبيد والقانون المحلي وترخيص الطيران ملزمة دائماً.

### طريقة الاستخدام
1. افتح [رابط المعاينة](https://murtaza-omr.github.io/drone-agri-spray-planner/).
2. اختر إعداد بداية قريباً لطائرتك (10/20/30/40 لتر) أو أدخل أرقامك: أبعاد الحقل، معدل الرش من الملصق، السرعة، عرض الرش والتداخل.
3. أدخل الخزان والفوهات وضغط التشغيل وجرعة المنتج وسعره وطقس الموقع الحالي.
4. اقرأ لوحة التحكم والحكم والتحذيرات، وراجع خريطة الخطوط وجدول الحمولات.
5. قبل الرش الحقيقي اعمل معايرة كأس لفوهة واحدة وصحّح السرعة أو الضغط، ثم احفظ الخطة وصدّرها.

## English
A real engineering planner for agricultural spray-drone missions from your actual field and aircraft numbers: application rate (L/ha), speed, swath and overlap give the required total flow `Flow = Rate × Speed × Spacing ÷ 600`, nozzle capacity at operating pressure (scales with √pressure), tank loads with a product/water schedule per load, back-and-forth spray passes on an animated field map, full mission time (spraying + turns + refill/battery), a transparent drift-safety score from wind, height, droplet size, temperature and humidity with a Go/Caution/No-Go verdict, a real catch-test calibration computing your actual rate and corrected speed or pressure, cost per hectare vs ground spraying, and saved plans with CSV/JSON export. Prominent dashboard with 8 live indicators and a flow-vs-speed chart — all locally in the browser, bilingual Arabic RTL / English, with the Sabouna AI assistant.

> Honest model: standard rate, flow and time math from your inputs; real deposition depends on nozzle pattern, rotor downwash, terrain and shifting wind. This is an engineering planner, not a spray permit: the pesticide label, local law and flight licensing are always binding.

### How to use
1. Open the [live preview](https://murtaza-omr.github.io/drone-agri-spray-planner/).
2. Pick a preset close to your aircraft (10/20/30/40 L) or enter your numbers: field size, label rate, speed, swath and overlap.
3. Enter tank, nozzles, operating pressure, product dose and price, and current site weather.
4. Read the dashboard, verdict and warnings; review the pass map and load schedule.
5. Before real spraying, catch-test one nozzle, correct speed or pressure, then save and export the plan.

## بحث | Search
drone spray calculator, agricultural drone application rate, nozzle flow calculator, spray drift, catch test calibration, tank loads, cost per hectare, Arabic RTL, حاسبة رش المسيّرة الزراعية، معدل الرش، تدفق الفوهات، انجراف الرش، معايرة الكأس، هندسة طائرات مسيّرة، صابونة AI، المبرمج مرتضى، Programmer Mortada

**الاعتماد | Credit:** المبرمج مرتضى / Programmer Mortada

## للتواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
