# 🔭 Polaris Nexus · بولاريس نيكسس

> مستكشف لحظي لبيانات السماء بالأشعة تحت الحمراء من تلسكوب **NASA SPHEREx**، يكشف النجوم المتحركة والأقزام البنية والكويكبات بالقياس الفعلي من البيانات الخام. بُني لتحدي **NASA Space Apps Challenge 2026** (تحدي Planet X and SPHEREx).

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 الفكرة

SPHEREx يمسح السماء كلها بأطوال موجية متعددة في الأشعة تحت الحمراء، ويرجع لنفس البقعة عشرات أو مئات المرات خلال السنة. الفكرة: لو جمعنا كل الصور اللي التقطها لنقطة معينة، ووحّدنا اتجاهها ومقياسها، وعرضناها ورا بعض كفيلم، فأي جسم يتحرك بالنسبة للخلفية الثابتة يبان بوضوح للعين.

المستخدم يدخل إحداثيات (RA/Dec) أو اسم هدف معروف، والنظام:
1. يبحث في أرشيف NASA عن كل لقطات SPHEREx اللي تغطي النقطة.
2. يقرأ من كل ملف FITS المنطقة المطلوبة فقط، بدل تنزيل الملف كامل.
3. يعيد إسقاط كل صورة على شبكة موحّدة باتجاه الشمال.
4. يبث الصور للمتصفح أول بأول عبر WebSocket.
5. يقيس موقع المصدر في كل صورة بدقة أقل من البكسل، ويحسب الحركة الذاتية ومنحنى الضوء.

---

## 🏗️ المعمارية

```
┌──────────────── Frontend (React 19 + Vite + TS) ────────────────┐
│  Explore · Science · Embed · Ask Polaris (AI) · 3D Sky (R3F)     │
│  decode.ts (float16 → canvas) · render.ts · timemachine.ts       │
└───────────────▲──────────────────────────────▲──────────────────┘
                │ WebSocket (deflate, heartbeat) │ REST (DRF)
┌───────────────┴──────────────────────────────┴──────────────────┐
│              Django 5 + Channels (ASGI / Uvicorn workers)         │
│  consumers.py ─► streams.py ─► spherex.py / wise.py               │
│                     │            (IRSA SIA2 + AWS S3 mirror)      │
│                     ├─► analysis.py (PSF, proper motion, LC)      │
│                     ├─► catalogs.py / gaia.py / asteroids.py      │
│                     └─► bundles cache + locks.py (fcntl)          │
│  assistant.py (Gemini tool-calling, rate-limited)                 │
└──────────────────────────────────────────────────────────────────┘
```

### 1) طبقة الوصول للبيانات: `spherex.py`
- **الاكتشاف:** استعلام IRSA عبر بروتوكول **SIA2** (باستخدام `pyvo`) للحصول على كل اللقطات اللي تغطي الإحداثيات. يدعم أكثر من إصدار بيانات (QR2 وDR1 وQR3)، ويرتّب الإصدارات بحيث الأحدث يغلب. إضافة إصدار جديد تكفيها إضافة اسمه في الإعدادات.
- **قراءة جزئية لملفات FITS:** بدل تنزيل ملف الصورة كامل (عشرات الميغابايت)، النظام يقرأ المنطقة المطلوبة فقط من مرآة AWS المفتوحة (`s3://nasa-irsa-spherex`)، ويرجع لـ HTTPS من IRSA إذا ما توفرت. هذا يقلل حجم التنزيل بشكل كبير.
- **إعادة الإسقاط:** كل صورة تُحوّل على شبكة WCS موحّدة باتجاه الشمال (`reproject`)، عشان تتطابق الصور بكسل ببكسل مهما كان اتجاه التلسكوب وقت الالتقاط.
- **الطول الموجي لكل بكسل:** SPHEREx يستخدم فلاتر متدرجة (LVF)، يعني الطول الموجي يختلف من بكسل لبكسل. النظام يقرأ جدول الطول الموجي الدقيق لكل بكسل ويستخدمه في منحنيات الضوء.

### 2) طبقة التحليل العلمي: `analysis.py`
- **قياس الموقع بدقة أقل من البكسل:** يركّب دالة Gaussian ثنائية الأبعاد على المصدر (PSF fit) لاستخراج المركز وخطئه.
- **حساب الحركة الذاتية:** انحدار خطي للموقع مقابل الزمن مع استبعاد القيم الشاذة (sigma clipping).
- **التركيب على مستوى الزيارة:** أهم درس تعلمناه. الأخطاء بين لقطات نفس الزيارة مترابطة (بسبب التشبع واتجاه الـ PSF)، والتعامل معها كلقطات مستقلة خلّى نجم ثابت (RW Aur) يظهر كأنه يتحرك بدلالة 6σ. الحل كان تجميع اللقطات حسب الزيارة، وإضافة حد أدنى للخطأ النظامي (0.08 بكسل).
- **منحنيات الضوء:** مطابقة اللقطات اللي طولها الموجي ضمن نافذة ±2.8% (عنصر تحليل طيفي واحد)، ثم البحث عن الدورية بين 30 و600 يوم.
- **قاعدة علمية صارمة:** البحث عن المصدر يبدأ من مركز الحقل وليس من مسار الكتالوج، عشان النتيجة ما تتأثر بما نتوقع نشوفه. ونجم ثابت ما يُعتبر اكتشاف.

### 3) آلة الزمن (16 سنة): `wise.py`
SPHEREx لوحده يعطي سنة واحدة، وهي قصيرة لقياس الأجسام البطيئة. لذلك يجلب النظام لقطات **WISE (2010)** و**NEOWISE (2014–2024)** بالنطاق W2 (4.6 ميكرون)، وهو نفس لون نطاق SPHEREx رقم 6 تقريبًا (4.42–5.00 ميكرون). يجمع اللقطات حسب الزيارة، ويضعها على نفس الشبكة، ثم يتتبع المصدر من زيارة لزيارة بدون الاعتماد على أي كتالوج.

### 4) طبقات الكتالوجات
- **Gaia DR3** و**CatWISE**: تُرسم مواقع النجوم المعروفة محسوبة لتاريخ كل صورة.
- **الكويكبات المعروفة** عبر خدمة IMCCE SkyBoT. اخترتها بدل JPL sb_ident لأنها تعطي نفس النتائج في 2–9 ثوانٍ مقابل حوالي 57 ثانية.
- **أعلام جودة البيانات:** اكتشفنا أن بعض بتات `FLAGS` في SPHEREx تنطلق على قلب النجوم الساطعة مع أن قيمها صحيحة، وحجبها كان يمسح نجم Barnard من الصورة، فصار التعامل معها انتقائيًا.

### 5) المساعد الذكي "Ask Polaris": `assistant.py`
- مبني على **Google Gemini** مع **Tool Calling**: يفهم أسئلة بالعربي والإنجليزي، ويقدر يفتح هدف أو يبدّل نوع العرض بنفسه.
- **ما يختلق أرقام:** يُعطى القياسات الحية المعروضة على الشاشة كسياق، وتعليماته تمنعه من ذكر أي قيمة ما قاسها النظام. إجاباته مُعلّمة بأنها مولّدة بالذكاء الاصطناعي.
- **الاعتمادية:** يتنقّل بين أكثر من نموذج إذا فشل واحد، وفيه كاش للإجابات وحد طلبات لكل IP.

---

## ⚡ الأداء والتوسّع

التحدي: تحكيم المسابقة يعني أن عدد كبير من الناس يفتحون نفس الأهداف في نفس اللحظة، وكل طلب جديد يكلّف تنزيل عشرات الملفات وتركيبات رياضية.

| الحل | كيف يشتغل |
|---|---|
| **حِزم قابلة للإعادة (Replayable Bundles)** | أي بث يكتمل يُحفظ كرسائل جاهزة للإرسال، والزائر اللي بعده يُخدم بإعادة تشغيلها بدون تنزيل ولا حساب |
| **دمج الطلبات المتطابقة** | داخل نفس العامل عبر `in-flight future`، وبين العمال عبر قفل ملفات (`fcntl`). نفس الملف ما يتنزل مرتين |
| **Semaphore** | الطلبات الباردة تنتظر في طابور بدل ما تخنق السيرفر |
| **تحميل مسبق** | أمر `prefetch_targets` يبني أهداف التحدي الخمسة عند كل تشغيل |
| **نقل مضغوط** | الصور بصيغة `float16` (نصف الحجم)، وضغط WebSocket لكل رسالة، ونبضات كل 15 ثانية، وإعادة اتصال تلقائية |
| **عمّال مضبوطين** | `start.sh` يحسب عدد عمال Uvicorn من عدد المعالجات وحد الذاكرة في الحاوية |
| **حد طلبات لكل IP** | مضبوط ليناسب شبكات القاعات المشتركة |

**نتائج اختبار التحمّل:**
- محليًا (3 عمال): 200 زائر متزامن، بدون أي خطأ، والمسح الكامل p95 = 2.3 ثانية.
- على الإنتاج (6 معالجات، 4GB): 50 زائر، بدون أي خطأ، وأول صورة p50 = 1.5 ثانية. قبل هذي التحسينات كانت 113 ثانية لـ 20 زائر.

---

## 🧪 التحقق العلمي

قِيست النتائج على الموقع المنشور من بيانات SPHEREx DR1 وQR3، وقورنت بـ Gaia DR3 والأبحاث المنشورة:

| الهدف | عدد اللقطات | الحركة المقاسة | المرجع | التطابق |
|---|---|---|---|---|
| Barnard's Star | 364 | 12.9σ متحرك | Gaia DR3 | 0.4σ |
| ε Indi B | 467 | 11.1σ متحرك | Gaia DR3 | 0.5σ |
| RW Aur (ثابت) | 336 | 1.3σ ← ثابت ✓ | Gaia DR3 | 1.3σ |
| R Dra (ثابت) | 548 | 1.1σ ← ثابت ✓ | Gaia DR3 | 1.0σ |
| **WISE 0855** (16 سنة) | 24 زيارة | **8.18″/سنة** | ≈8.1″/سنة (Luhman 2014) | ≈1%، بدلالة 392σ |

- **منحنى الضوء لـ R Dra:** متغير بأكثر من 0.75 قدر، ودورته المقاسة 247.1 يوم مقابل 245.6 يوم في المراجع.
- **WISE 0855** (قزم بني بارد جدًا، حوالي 250 كلفن): SPHEREx لوحده أعطى 2.9σ فقط، والخط الزمني الطويل حوّله لجسم متحرك بشكل قاطع.
- مصدر ساطع ظهر في زيارة وحدة قرب WISE 0855 ولا يطابق أي كويكب معروف. سجّلناه "غير مفسّر" ولم ندّعِ أنه اكتشاف.

**13 اختبار وحدة** تغطي: المراكز تحت البكسل، استرجاع الحركة الذاتية، "النجم الثابت ليس اكتشافًا"، إيجاد الدورية، جدول الأطوال الموجية، تحليل الأسماء والإحداثيات، الـ API، وحد طلبات المساعد.

---

## 🖥️ الواجهة
- عروض متعددة: فيديو، وميض (Blink)، فرق (Difference)، تكديس عميق (Deep Stack).
- **سماء ثلاثية الأبعاد** بـ React Three Fiber.
- بطاقة "قصة" تشرح النتيجة بلغة بسيطة، ووضعان: مستكشف وعالِم.
- عربي وإنجليزي مع دعم RTL، وتصميم متجاوب حتى عرض 375px.
- روابط مشاركة وتضمين (`/embed`) وتصدير فيديو.
- صفحة `/science` تعرض منهجية التحقق كاملة.

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Backend | Python 3.12 · Django 5 · Django Channels · DRF · Uvicorn/Daphne |
| Astronomy | Astropy · pyvo · reproject · NumPy · SciPy |
| Frontend | React 19 · Vite · TypeScript · React Three Fiber · Tailwind CSS 4 · Framer Motion |
| Data | NASA IRSA (SPHEREx, WISE/NEOWISE) · AWS Open Data · Gaia DR3 · CatWISE · IMCCE SkyBoT |
| AI | Google Gemini (Function Calling) |
| DevOps | Docker · Railway / Cranl · Persistent Volume للكاش · Health checks |

---

## 🇬🇧 English Summary

**Polaris Nexus** is a real-time explorer for NASA SPHEREx infrared data, built for NASA Space Apps Challenge 2026.

**Pipeline:** IRSA SIA2 discovery → partial FITS reads from the AWS open-data mirror → north-up WCS reprojection onto a common grid → float16 frames streamed over WebSocket (Django Channels) → sub-pixel PSF centroids → visit-level proper-motion fit with a systematic floor → wavelength-matched light curves and period search.

**16-year time machine:** WISE/NEOWISE W2 visits are co-added and placed on the same grid as SPHEREx band 6, then tracked without a catalogue. For WISE 0855 the 16-year track gives 8.18″/yr, about 1% from the published value at 392σ.

**Scaling:** finished streams are stored as replayable bundles. Identical cold requests are merged within a worker (in-flight futures) and across workers (fcntl file locks). Workers are sized from CPU count and cgroup memory. In production, 50 concurrent users saw zero errors and a first-image p50 of 1.5 s, down from 113 s before these changes.

**AI assistant:** Gemini with tool calling. It is grounded in the live measurements, never invents values, falls back across models, and is rate-limited per IP.

**Stack:** Django 5 · Channels · Astropy · reproject · React 19 · TypeScript · Three.js (R3F) · Tailwind 4 · Gemini · Docker

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
