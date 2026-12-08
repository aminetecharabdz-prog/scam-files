# SCAM FILES — عقل القناة (v2) — اقرأه كاملًا قبل أي عمل

> الملفات المرتبطة: `SCAM_FILES_KIT.md` = كل الكود المعتمد (الشخصيات، قالب الحلقة، الصوتيات). لا تبدأ من الصفر أبدًا: استرجع الكود من الـ KIT ثم صمم مشاهد جديدة حسب الموضوع.

## 1) القناة
- **SCAM FILES**: كل فيديو "ملف قضية" مرقّم (#001، #002…). قصص/خدع احتيال حقيقية في أمريكا، تُحكى بصيغة "you" (المشاهد هو الضحية)، وتنتهي بنصيحة واحدة واضحة.
- الجمهور: أمريكيون 25–60 + من يرسل الفيديو لعائلته. اللغة: إنجليزية أمريكية.
- **المدة: ≈35 ثانية، حد أقصى مطلق 40 ث** (قرار المالك 6 ديسمبر 2026).

## 2) سير العمل عند «نيو فيديو» / «new video» / «فيديو جديد»
1. نفّذ `git pull` ثم اقرأ سجل الحلقات (القسم 12). **رقم الحلقة الجديدة = أكبر رقم موجود في السجل + 1، مهما كانت حالته (محجوز / قيد البناء / جاهز / منشور).** المستخدم يفتح عدة جلسات بالتوازي، فكل جلسة تحجز رقمها فورًا. لا تكرر موضوعًا موجودًا في السجل (حتى المحجوز).
2. **فحص الترند (2–3 بحثات فقط)**: هل هناك خدعة/احتيال ترند الآن في أمريكا (أخبار، تحذير FTC/FBI/BBB، موسم: أعياد، ضرائب، سفر، Black Friday، كوارث، انتخابات، إطلاق منتج)؟ إذا نعم وله علاقة بالنيش → هو الموضوع. إذا لا → خذ أقوى موضوع غير مستعمل من بنك المواضيع (القسم 13).
3. تحقق من كل رقم/حقيقة من مصدرين. لا أرقام غير متحقق منها، لا أسماء ضحايا غير منشورة.
4. **احجز الرقم فورًا قبل إرسال السكريبت**: نفّذ `git pull` وأعد قراءة هذا الملف مباشرة قبل الكتابة، فإن ظهر رقم أكبر أضافته جلسة أخرى خذ الرقم التالي. أضف سطرًا في السجل بحالة «محجوز — سكريبت أُرسل» واحذف الموضوع من البنك إن كان منه، ثم `git commit` + `git push`.
5. ولّد الصوت بنفسك بـ `tools/tts.py` (Algenib) وأكمل الفيديو مباشرة (انظر CLAUDE.md «الصوت التلقائي»). فقط إذا فشل التوليد (حصة/خطأ): أرسل للمستخدم رقم الحلقة + اسم الموضوع + سطر لماذا هو قوي + **STYLE INSTRUCTIONS** + **SCRIPT** جاهزين للصق في Google AI Studio.
6. المستخدم يسجّل ويضع الملف في `audio/` → ابنِ الفيديو كاملًا (القسم 7) بنفس الرقم المحجوز → افحص (القسم 10) → سلّم (القسم 11) → حدّث سطر الحلقة في السجل إلى «جاهز» (`git pull` قبل الكتابة حتى لا تمسح سطور جلسات أخرى) ثم commit + push.
- لا تسأل أسئلة غير ضرورية. لا تطلب تعديلات. الفيديو الأول يجب أن يكون نهائيًا بلا أخطاء.

## 3) السكريبت (أهم شيء: الهوك والقصة 10/10)
- **75–85 كلمة** (≈30–35 ث بعد قص الصمت بإيقاع Algenib). Algenib يضع وقفات طويلة بين الجمل (تسجيل 95 كلمة خرج 45 ث؛ 93 كلمة خرجت 47 ث؛ 97 كلمة خرجت 47.5 ث → بعد قص الصمت 38.3 ث). **إذا خرج التسجيل أطول من 37 ث: أولًا اختصر الصمت** (كشف الصمت −40dB بنوافذ 10ms، قص كل وقفة ≥0.35 ث إلى 0.30 ث، و0.55 ث بعد "worst part"، مع fade 6ms)، ثم atempo حتى 1.05 كحد أقصى.
- **الهوك (أول 2 ث)**: جملة صادمة/أمر مباشر/تناقض يُفهم فورًا ويخص المشاهد الآن. أمثلة على الصيغ: "Your flight just got cancelled. Whatever you do… don't Google the airline's number." / "A stranger sent you $500. Sending it back will cost you $500." تجنب المقدمات والأسماء والتواريخ في الهوك.
- **الهيكل**: هوك → موقف يعيشه المشاهد ("you") → الخدعة خطوة بخطوة بإيقاع متسارع (حلقة فضول كل 5–7 ث) → "And here's the worst part." → الكشف/الحقيقة الصادمة → نصيحة واحدة قابلة للتطبيق → **جملة الحلقة** تقود حرفيًا إلى أول جملة (مثل: "Because this week… flights will get cancelled." → "Your flight just got cancelled.").
- يجب أن يشعر المشاهد أن القصة عنه (تفاصيل يومية: الطابور، الإشعار، الاستعجال).
- ممنوع: تعليمات تنفيذ الاحتيال، أرقام غير متحقق منها.

## 4) الصوت (Google AI Studio — يُولَّد تلقائيًا بـ `tools/tts.py`)
- **Algenib** (ثابت للقناة). الستايل أدناه يذهب في `--style`، والسكريبت في `--script` (الوقفات `<short pause>`، لا [tags] مزاجية).
- STYLE INSTRUCTIONS (عدّل حسب القصة، احتفظ بالروح): low gravelly American true-crime narrator speaking TO the listener, tense, cinematic, medium-fast, no filler. Hook = breaking news + urgent warning. Quoted scammer lines in a fake friendly voice then snap back. "And here's the worst part" slow, quiet, heavy. Warning line firm like advice to family. Last line trails off unfinished.
- SCRIPT: جمل قصيرة، سطر لكل جملة، "..." للوقفات.

## 5) الهوية البصرية
- الألوان: أحمر `#FF3B30` (خطر)، أصفر `#FFD60A` (تمييز)، أزرق `#3B82F6` (Joe)، أخضر `#22C55E` (أمان/حل)، نص `#F5F7FF`، حدود `#0B1022`.
- **الخلفيات: ملونة ومصممة بإتقان، لا خلفية سوداء فارغة.** كل موضوع له أماكنه الحقيقية المرسومة بتفاصيل (مطار بسماء غروب/برج/مدرج، شارع، بيت، بنك، متجر، مركز اتصال بإضاءة حمراء، شاشات بخلفية bokeh ملونة).
- **الرسوم واقعية ومتقنة**: أي شيء يُرسم (طائرة، سيارة، هاتف، بطاقة، طرد…) يُرسم بتفاصيل حقيقية (ظلال، تدرجات، نوافذ، عجلات…) مثل `Plane` في الـ KIT. ممنوع الأشكال البدائية.
- الشارة الثابتة: أعلى اليسار "SCAM FILES" (أحمر بحد داكن) + "#00X" + شريط تقدم أصفر رفيع أعلى الشاشة.
- **لا تشابه بين الحلقات**: كل حلقة تصمم مشاهدها الخاصة حسب موضوعها (أماكن، أدوات، انتقالات). يبقى ثابتًا فقط: الشخصيات، الألوان، الشارة، الترجمة.
- لا إيموجي داخل الفيديو (قد لا تظهر في الرندر)؛ ارسم الأيقونات SVG. الرموز البسيطة ✓ ✈ ☎ تعمل.

## 6) الشخصيات (ثابتة — الكود في الـ KIT: `chars.tsx`)
- **JOE (المشاهد/الضحية)**: رأس كبير بلون بشرة، قبعة صفراء عليها شارة حمراء "!"، هودي أزرق، جينز، حذاء أبيض بنعل أصفر. تعابير: n, shock, happy, worry, sad, angry, think. يرمش ويتنفس، يمسك الهاتف (R/ear)، يمشي (walk)، يجلس (sit)، يضع يديه على رأسه عند الصدمة.
- **THE HOOD (المحتال)**: هودي أحمر، وجه أسود فارغ بعيون صفراء متوهجة وابتسامة أسنان، سماعة رأس (headset) عند الاحتيال الهاتفي. reveal 0→1 = لحظة الكشف.
- **حجم الشخصيات كبير**: الشخصية الرئيسية في المشهد s≈0.95–1.1 (≈ نصف الشاشة تقريبًا). الشخصيات تتفاعل مع كل جملة (تعبير/حركة تتغير مع الكلمات).

## 7) قواعد البناء (Remotion 4.0.250 + Whisper)
1. شغّل سكيل `video-tools-setup`، ثم استرجع الكود من الـ KIT إلى `~/video-env` (chars.tsx + EpTemplate.tsx كقالب للأدوات: Wrap/Cam/Bokeh/PhoneUI/Captions/HUD/Flash). ملاحظة: استعمل `$HOME` دائمًا، والمسارات `/home/claude/...` داخل KIT تُستبدل بـ `$HOME/...`. حمّل خطوط Archivo Black و Montserrat 800 أيضًا في FontFace (@fontsource/archivo-black و @fontsource/montserrat)، وثبّت @remotion/bundler@4.0.250 لسكريبت stills. **ثبّت `typescript@5.6`** (أحدث typescript يكسر esbuild-loader في Remotion 4.0.250: خطأ "Cannot read properties of undefined (reading 'readFile')").
2. Whisper: faster-whisper small.en، word timestamps (tx.py: soundfile على 16kHz). صحّح أخطاء الكلمات في words.json (مثل tapped→tap، دمج "80" + "%"، Zell→Zelle).
3. مشهد لكل 2–4 ث، كل مشهد ومؤثراته مربوطة بتوقيت الكلمات. حركة كاميرا خفيفة مستمرة، انتقالات متنوعة (whip, zoom-through, iris, glitch, up)، لا شيء ثابت أكثر من 1.5 ث.
4. **تخطيط الشاشة 1080×1920 (إلزامي):**
   - منطقة المحتوى: y = 185 → 1265 (الشخصيات أقدامها ≤ 1265، الهواتف/البطاقات/اللوحات داخلها).
   - **شريط الترجمة: y = 1290 → 1450 محجوز للترجمة فقط.**
   - y > 1460: خلفية فقط (واجهة تيك توك: العنوان والوصف).
   - يمين x > 940: لا نصوص ولا عناصر مهمة (أزرار اللايك). يسار ≥ 56.
   - الشارة: y 116–170 أعلى اليسار؛ لا شيء يدخلها (انتبه للعناصر المتحركة للأعلى، مثل قفل يُفتح).
   - Joe بحجم s=1 عند y=1262: أعلى القبعة ≈ y 640 → أي بطاقة فوقه يجب أن تنتهي قبل y≈650.
5. **ممنوع التداخل نهائيًا**: لا ترجمة فوق وجه/شخصية/موشن، لا موشن فوق شخصية، لا نص فوق نص (الكونفيتي والجزيئات تُرسم خلف الهاتف لا فوق نصه)، لا نص يخرج من إطاره (استعمل whiteSpace:nowrap + overflow:hidden، وفي SVG textLength + lengthAdjust). الشخصية في جانب والعنصر (هاتف/لوحة) في الجانب الآخر.
6. **الترجمة (أسلوب الحلقة #001 المعتمد)**: Archivo Black، حتى 84px، أبيض بحد أسود 12px + ظل، الكلمة المنطوقة صفراء ومكبرة قليلًا، كلمات الخطر حمراء، كلمات الحل خضراء (حدّدها بتوقيت الكلمة لا بنصها، لأن نفس الكلمة قد تكون خطرًا مرة وحلًا مرة)، 1–3 كلمات في المجموعة، كلمة بكلمة مع Whisper. تُخفى فقط حين يظهر نفس النص كعنوان كبير.
7. **التفاعل مع الجمهور (في كل حلقة، كملصقات بصرية داخل منطقة المحتوى دون تداخل):**
   - ملصق مقارنة في منتصف القصة: «❤️ Like = I'd fall for it · 🔖 Save = I'd catch it» (القلب وعلامة الحفظ أيقونات SVG) أو استطلاع "Would YOU…? YES/NO" بنسب متحركة.
   - ملصق قرب النهاية: «SEND THIS to someone who…» أو «Comment "SAFE" if…».
8. **الحلقة (Loop)**: آخر مشهد يعيد أول مشهد بنفس المكونات بمتغير t مشترك (Hook(t)) بحيث آخر إطار = ما قبل أول إطار مباشرة.

## 8) الصوتيات (الكود في الـ KIT: audio/)
- **الموسيقى**: هادئة ومشوقة تناسب القصة (pad دافئ + وتريات منخفضة + بيانو متقطع + تكتكة ناعمة، نبض قلب في التوتر، صمت تقريبًا عند "worst part"، نغمة أخف عند النصيحة). عبر tinysoundfont + GeneralUser GS. **ممنوع**: طبول صاخبة، أربجيات سريعة مزعجة.
- المستوى: الموسيقى أخفض من الصوت بـ **13 dB تقريبًا** (voice ≈ −20/−22 dB RMS، music ≈ −33/−35)، مع ducking 40% تحت الكلام (معامل الموسيقى 0.17 أو 0.12 حسب الموسيقى — قِس RMS واضبط حتى الفارق ≈13 dB).
- المؤثرات: خفيفة جدًا (≈ −40 dB RMS إجمالًا)، مؤثر لكل حدث بصري مهم فقط (flip، tap، رنين، whoosh في الانتقالات).
- التسليم: alimiter ثم loudnorm مرحلتين → −14/−15 LUFS، ذروة ≤ −1.5 dBTP (ترميز AAC يرفع الذروة ~0.5 dB، فاجعل limit ≈ 0.73 قبل الترميز وقِس على ملف MP4 النهائي).

## 9) توفير الاستهلاك (إلزامي)
- لا تقرأ ملفات كبيرة بلا حاجة؛ عدّل بـ python replace بدل إعادة كتابة الملفات.
- فحص بصري: contact sheet واحد أو اثنان (10 إطارات scale 0.4) فقط، ثم رندر كامل واحد (في الخلفية أثناء بناء الصوت). لا تشاهد الفيديو النهائي إطارًا إطارًا.
- بحث الترند: 2–3 بحثات بحد أقصى. ردود قصيرة.
- قبل البناء افحص `~/video-env/src` و`~/sf00X`: قد تجد عملًا سابقًا لنفس الحلقة (مثل Ep6.tsx) — أعد استعماله بتحديث توقيتات T من words.json الجديد بدل إعادة الكتابة.

## 10) فحص الجودة قبل التسليم
- contact sheet: لا تداخل، لا نص خارج إطاره، لا شيء في الزوايا العمياء، الشخصيات كبيرة، الخلفيات ملونة، الرسوم متقنة.
- أول 3 ث وآخر 3 ث متطابقة (Loop). المدة ≤ 40 ث. الصوت −14/−15 LUFS.
- تقييم صادق: الهوك، القصة، التصميم، الموشن، الشخصيات، الصوتيات، الترجمة، الدقة. أي بند < 9 → أصلحه قبل التسليم.

## 11) التسليم (رسالة قصيرة)
1. ملف MP4 في `out/SF00X.mp4`.
2. **نص تيك توك** بهذا الترتيب (بالإنجليزية): سطر هوك ≤80 حرفًا فيه الكلمة المفتاحية للبحث → جملة أو جملتان سياق بكلمات البحث الطبيعية (المجموع 150–300 حرف) → سؤال يدفع للتعليق → سطر أخير: 4–6 هاشتاغات (2 عامة مثل #scam #scamalert + 2–3 خاصة بالموضوع + #scamfiles).
3. **تعليق مثبت**: سؤال/مقارنة تفاعلية (مثل: "❤️ = you'd fall for it, 🔖 = you'd catch it. Let's see who wins 👇").
4. **برومبت الصورة المصغرة** (بالإنجليزية) بهذا القالب:
   > Vertical 9:16 TikTok cover, 1080x1920, bold flat-vector cartoon with thick dark-navy outlines and soft shading. Brand palette only: red #FF3B30, yellow #FFD60A, blue #3B82F6, green #22C55E, navy #0B1022. Character JOE: big round head, light skin, brown hair, yellow baseball cap with a small red "!" badge, blue hoodie, shocked face. Villain THE HOOD: red hoodie, black void face with glowing yellow slanted eyes and a toothy grin, [headset if phone scam]. Scene: [المشهد المناسب للهوك]. Huge headline text at top: "[2–4 كلمات هوك]" in heavy white sans-serif with thick black stroke, one key word in yellow/red. Small red "SCAM FILES" badge top-left. Keep the bottom 20% and right edge free of text. High contrast, cinematic lighting, no real logos.
5. سطر: Whisper ✅ · Remotion 4.0.250 ✅
6. حدّث سطر الحلقة في السجل (القسم 12) إلى «جاهز» مع ملخص المشاهد والمدة، ثم commit + push.

## 12) سجل الحلقات
> الحالات: محجوز — سكريبت أُرسل → جاهز → منشور. الرقم التالي دائمًا = أكبر رقم هنا + 1.

| # | الموضوع | الحالة |
|---|---|---|
| 001 | "Sent by mistake" (Venmo/Zelle) — أسلوب v1 القديم | منشور/تجريبي |
| 002 | رقم خدمة عملاء شركة الطيران المزيف في Google (أسبوع Thanksgiving) — **الأسلوب المعتمد v2** | جاهز |
| 003 | رسالة "Missed delivery" المزيفة من USPS ورسوم إعادة التوصيل (أسبوع Black Friday 2026) — مشاهد: شرفة بيت وحي بالغروب + شاحنة توصيل، قائمة طلبات، SMS + عداد 12 ساعة، ورقة $2، صفحة مزيفة، نموذج بطاقة، مزرعة هواتف SMS، خصومات البطاقة، "$0 redelivery"، تطبيق الناقل. 38.1 ث | جاهز |
| 004 | متاجر Black Friday المزيفة (outlet/final sale) + ترشيحها من شات بوتات AI — هوك: "The logo is real. The store you just paid... isn't." (NordVPN: +10,000 متجر مزيف، 166 علامة) | محجوز — سكريبت أُرسل |
| 005 | البنك "يتصل" من رقمه الحقيقي (caller ID spoofing) + "fraud alert" على مشتريات Black Friday → كود التحقق → "safe account" — هوك: "Your bank is calling. Their real number. It's still not your bank." — مشاهد: غرفة معيشة ليلية + أكياس تسوق + مكالمة واردة "YOUR BANK"، The Hood بسماعة خلف هوية المتصل، شارع متاجر Black Friday نيون، بطاقة FRAUD ALERT + تلفاز 55" وعداد $900، SMS بكود 482 913 + استطلاع "Would YOU read the code?"، بهو بنك + شاشة تحويل $8,354 إلى SAFE ACCOUNT، خزنة فولاذية، كشف The Hood "+$8,450" بإضاءة حمراء، قفل ذهبي يُفتح بالكود "ACCESS GRANTED"، استمارة Fraud Claim "YOU APPROVED IT" + "MAY BE DENIED"، قلب البطاقة لرقم الظهر + SEND THIS، loop "THIS WEEKEND" → رنين. 35.6 ث، −15.0 LUFS | جاهز |
| 006 | منتحل "FTC" يتصل: "رقم هاتفك يُستعمل في احتيال بالخارج وسيُقطع الليلة" → اسم موظف حقيقي "تحقق منه بنفسك" → "لا تخبر أحدًا" → تحويل لـ"ضابط" يطلب نقل المال — هوك: "The FTC is calling. Someone is using your phone number... for scams. And honestly? They're right." — مشاهد: غرفة معيشة ليلية + مكالمة واردة "Federal Trade Commission"، بطاقة رقمك تُستنسخ لهواتف بالخارج، The Hood بسماعة، مكتب حكومي بعلم وختم مخترع + CALM/OFFICIAL، لابتوب "Daniel Brooks" (اسم مخترع) + HE'S REAL + ملصق Like/Save، شاشة "LINE DEACTIVATION" + عداد + "CONFIDENTIAL · TELL NO ONE"، تحويل لـ"OFFICER"، تطبيق بنك → "Federal Safe Account"، worst part بإضاءة خافتة، كشف The Hood + "IT'S THIS CALL"، قواعد NEVER + درع أخضر، إغلاق المكالمة + ftc.gov + SEND THIS، loop للمكالمة. 36.3 ث، −15.0 LUFS | جاهز |
| 007 | بطاقة الهدية المُفرَّغة (gift card draining) قبل الشراء — هوك: "The gift card was empty... before you even bought it." — مشاهد: رف بطاقات هدايا بزينة أعياد (Joe يصدم برصيد $0.00)، صباح الكريسماس + شجرة + هاتف "Available balance $0.00"، "WEEKS EARLIER" ليلًا: The Hood يأخذ البطاقة، كشط الظهر + "STOLEN CODES"، الإرجاع للرف "LOOKS BRAND NEW" + ملصق Like/Save، "CARD TRACKER"، شاشة مقسومة YOU·CHECKOUT / THEM·SAME SECOND (الرصيد يُسحب)، كشف The Hood بإضاءة حمراء، "CARD = CASH"، عداد يُفرَّغ، 3 بطاقات نصائح + SEND THIS، loop للرف. 36.2 ث، −15.1 LUFS | جاهز |
| 008 | ⚠️ **نفس موضوع 004** (بُنيت في محادثة موازية قبل الحجز؛ الشارة داخل الفيديو تقول #004) — متجر Black Friday المزيف من إعلان سوشيال: "This store opened yesterday… vanishes the second you pay" → مصنع متاجر AI → "never buy from an ad, open the brand's real app" → 404. مشاهد: شارع ليلي + واجهة "MEGA OUTLET" تصعد/تتبخر (loop)، بطاقات −80%، فيد بإعلان، جاكيت $400→$79، موقع مزيف + ملصق Like/Save، Order confirmed، شرفة + تقويم أيام، كشف The Hood، مصنع AI + سير ناقل، Never shipped/Junk، التطبيق الرسمي، 404 + SEND THIS. علامة مخترعة NorthPeak. 38.5 ث. **انشر واحدة فقط من 004/008.** | جاهز |
| 009 | تبرعات Giving Tuesday المزيفة (1 ديسمبر 2026): فيديو طفل مريض + وجه مشهور مولَّد بـ AI + اسم يشبه جمعية كبيرة + "matching gift ends at midnight" + "ادفع بـ Zelle/Cash App" — هوك: "You just gave fifty dollars to save a child. That child... doesn't exist." — النصيحة: اكتب اسم الجمعية بنفسك وتبرّع من موقعها الرسمي بالبطاقة (FTC/FBI/AG/WI DFI). مشاهد: غرفة معيشة ليلية بنافذة ثلج + شجرة + أضواء، هاتف "Help save Lily" → THANK YOU → صورة الطفلة تتبكسل وتختفي + ختم FAKE، فيد سوشيال #GivingTuesday + مشهور مخترع ينزلق، بطاقتا الاسم (Children's ≈ Childrens) + عدسة، ضغطة DONATE $50 + قلوب، ساعة حائط قرب منتصف الليل + عداد 2X MATCH + ملصق Like/Save، شاشة دفع (البطاقة NOT ACCEPTED، Zelle) → SENT $50 + أوراق نقدية تطير، Joe جالس في الظلام (worst part)، غرفة شاشات حمراء: The Hood يرفع قناع المشهور + DEEPFAKE، SITE INFO "NOV 30 · 11:48 PM · SITE AGE 1 DAY" + The Hood على لابتوب بنافذة قمر، The Hood تمطر حوله النقود + الموقع 404، متصفح "Link from the ad" مشطوب + كتابة الاسم بنفسك → brighthope.org درع أخضر، الموقع الرسمي + بطاقة بنكية تنزلق + PROTECTED + SEND THIS، loop "THIS TUESDAY" → ضغطة DONATE. أسماء مخترعة (Bright Hope). 38.3 ث، −14.6 LUFS، ذروة −1.9 | جاهز |
| 010 | استنساخ صوت ابنتك بالذكاء الاصطناعي (مكالمة "حادث + كفالة") — هوك: "Your daughter is calling. She's crying... and it's HER voice." — النصيحة: كلمة سر عائلية + أغلق واتصل بها بنفسك (FBI) — مشاهد: غرفة معيشة ليلية بنافذة ثلج + شجرة + مكالمة واردة "MIA · Daughter" (شخصية الابنة الجديدة Mia) + VOICE MATCH 100%، لوحة تخيّل حادث سيارة ليلي ممطر، مكتب "محامٍ" مزيف R. COLE + "LAWYER" بين علامتي تنصيص، سجن + إشعار كفالة $8,000، شرفة بيت بإكليل + بطاقات CASH/GIFT CARDS/COURIER + The Hood كمندوب + PAY TODAY، مطبخ + ظرف $8,000 + ملصق Like/Save + IT'S HER، worst part بإظلام المطبخ، مقهى: Mia تعمل والهاتف في جيب المريلة + RECENT CALLS TODAY: 0 + NEVER CALLED، غرفة حمراء: The Hood ينسخ صوتها من منشور عام VOICE CLONE، بطاقة FAMILY SAFE WORD بقفل، اتصال بها بنفسك CONNECTED + SEND THIS، loop "ONE DAY..." → رنين. اسم مخترع (Mia, R. Cole). 38.0 ث، −14.8 LUFS، ذروة −1.9 | جاهز |
| 011 | مكالمة "نائب الشريف": فاتتك هيئة المحلفين + مذكرة توقيف → "سدّد اليوم بلا اعتقال" → أمر بالكتمان → إيداع نقدي في ATM (FTC يونيو 2026 + ساراسوتا نوفمبر 2026: ضحية خسرت +$40,000) — هوك: "A deputy is calling. You missed jury duty... and there's a warrant with YOUR name on it." — مشاهد: غرفة معيشة ليلية + مكالمة "SHERIFF'S OFFICE" بنجمة وأضواء شرطة على النافذة، محكمة بالغروب + JURY SUMMONS بختم MISSED ثم ARREST WARRANT "NAME: YOU"، خريطة حي ليلية + دبوس على بيتك "1428 MAPLE ST" + The Hood بسماعة + PUBLIC RECORDS، مطابقة رقم الموقع مع caller ID + MATCH ✓، شاشة مقسومة YOU / "DEPUTY" (The Hood بقبعة شريف) + فقاعة الكلام + CLEAR IT TODAY / NO ARREST، سيارة ليلًا + عداد مكالمة 00:47 + ختم TELL NO ONE، متجر 24H + CASH ATM والنقود تدخل + ملصق Like/Save، worst part بإظلام وJoe حزين، غرفة حمراء + كشف The Hood + COURT RECORDS "NONE" + ختم FAKE، خريطة فلوريدا + عداد $40,000+ + إيصالات ATM DEPOSIT تتكدس، COURTS NEVER CALL FOR MONEY + CALL ENDED + Clerk of Court من موقع .gov CONNECTED + SEND THIS، loop "TONIGHT" → رنين. أرقام/عناوين مخترعة (555). 33.4 ث، −15.1 LUFS، ذروة −1.6 | جاهز |
| 012 | كود Google Voice في Marketplace: "مشتري" يطلب كودًا من 6 أرقام "ليتأكد أنك حقيقي" → الكود يربط رقمك برقم Google Voice يستعمله المحتال في احتيالات أخرى (FTC، AARP) — هوك: "The buyer just wants a six-digit code... to prove you're REAL." — مشاهد: غرفة معيشة ليلية + بطاقة 6-DIGIT CODE + محادثة Marketplace مع "Mike" وإشعار الكود، تصوير الكنبة + $150 + رسالة بعد 0:04، المحادثة "Before I drive over / I'm texting you a code / Just read it back" + ملصق Like/Save، بطاقة رسالة Google + شطب "MIKE"، هاتفك وهاتف Google Voice يُربطان بسلسلة وقفل + The Hood، كشف The Hood، شبكة احتيالات (FAKE RENTAL/TICKETS/PUPPY/LOAN) + TIED TO YOU، بطاقة الكود + درع ONLY YOU + NEVER + SEND THIS، loop "TONIGHT…". 34.2 ث، −15.2 LUFS، ذروة −1.8 — SCAM_FILES_v4 | جاهز |
| 013 | احتيال "الاسترجاع" (Recovery scam): بعد خسارتك $2,400 لمتجر مزيف يتصل "Federal Fraud Recovery Unit" يعرف المبلغ والتاريخ والمتجر → "وجدنا أموالك، فقط رسوم $500" → لأن اسمك على قائمة "دفعوا مرة" — هوك: "You got scammed. Then someone offered to get your money BACK." — النصيحة: لا جهة حقيقية تطلب رسومًا لاسترجاع أموالك، أغلق الخط (FTC أغسطس 2026). مشاهد: غرفة معيشة ليلية + هاتف بنك "−$2,400" + ختم SCAMMED، مكالمة واردة بختم مخترع + "MONEY BACK"، مكتب وهمي + لافتة "FEDERAL FRAUD RECOVERY UNIT" بين علامتي تنصيص + The Hood بسماعة، شاشة VICTIM FILE وعداد $2,400 + EXACT MATCH، تقويم NOV 27 + متجر NorthPeak "GONE"، بطاقة FUNDS LOCATED + RELEASE FEE $500 + ملصق Like/Save، worst part بإظلام وJoe جالس، غرفة حمراء: The Hood يكشف وجهه + قائمة THE LIST → ALREADY PAID مع YOU مُحاط، بطاقة REAL AGENCIES NEVER CHARGE، إغلاق المكالمة CALL ENDED + SEND THIS، loop: زر PAY $500 FEE → "−$2,400". أسماء مخترعة (NorthPeak, 555). 33.9 ث، −14.9 LUFS، ذروة −1.6 | جاهز |
| 014 | رسالة "رسوم طريق غير مدفوعة" المزيفة (Toll smishing): "$12.51 ادفع اليوم وإلا غرامات" → صفحة دفع مزيفة → البطاقة + كود البنك يضيف بطاقتك لمحفظة هاتفهم (FBI IC3 PSA أبريل 2024) — هوك: "You owe twelve dollars and fifty-one cents. And you weren't even DRIVING." — النصيحة: لا تدفع رسوم طريق من رسالة، افتح تطبيق حساب الطريق بنفسك. مشاهد: موقف حافلات ليلي ممطر (BUS 42 + حافلة تمر) + بطاقة رسالة $12.51 + سيارة مشطوبة، بوابة رسوم طريق سريع ليلًا + هاتف SMS + PAY TODAY + LATE FEES بعداد، لقطة قريبة لإصبع يضغط الرابط، بوابة دفع مزيفة TOLL SERVICES تمتلئ (الاسم، البطاقة، PAID) + LOOKS OFFICIAL، صفحة Verify your card + إشعار كود البنك + ملصق Like/Save، worst part بإظلام البوابة + TOLL RECORD 1→0 + ختم NO TOLL، غرفة حمراء: The Hood يكشف وجهه + البطاقة تطير إلى Wallet "CARD ADDED" + THEIR PHONE، متجر إلكترونيات: The Hood يدفع بالهاتف APPROVED ×3 + خصومات تتكدس، بطاقة NEVER PAY A TOLL FROM A TEXT + تطبيق My Toll Account $0.00 + SEND THIS، loop "TONIGHT" → الرسالة. أسماء/أرقام مخترعة (555، e-tollpay-us.info). 33.0 ث، −15.0 LUFS، ذروة −2.2 — SCAM_FILES_v6 | جاهز |
| 015 | رسالة "الرقم الخطأ" ("Hi, is this Mike?") تتحول لصداقة لأسابيع ثم تطبيق استثمار كريبتو مزيف (pig butchering) — هوك: "Hi... is this Mike? Don't answer that text. It's step one... of a scam that takes MONTHS." — النصيحة: لا ترد على رسالة "رقم خطأ" من غريب (احذف وبلّغ). مشاهد: غرفة معيشة ليلية + Joe على الكنبة + محادثة "Unknown" وعلامة منع، سلم خطوات STEP 1 → The Hood في القمة + تقويم WEEK 1→MONTH 5 + ختم MONTHS، المحادثة تتحول إلى "Lily" + قلوب، نافذة تدور ليل/نهار + عداد DAY 1→23 + رسائل Good morning، رسالة العم + مخطط أرباح + ملصق Like/Save + عملات FORTUNE، تطبيق CoinVault Pro (مخترع): $500 → $1,240 → DEPOSIT ALL $68,500 وبطاقة YOUR SAVINGS تنزل إلى $0، worst part بإظلام الغرفة، غرفة حمراء: FAKE APP ثم ADMIN PANEL "set balance = 68500" + FAKE PROFITS، صورة Lily تُقشَر → The Hood + 6 هواتف "Hi, is this Mike?" + COPY·PASTE·SEND، REPLY مشطوب + DELETE + REPORT JUNK + درع + SEND THIS، loop "TONIGHT…" → نقاط الكتابة. 35.5 ث، −14.9 LUFS، ذروة −1.8 — SCAM_FILES_v5 | جاهز |
| 016 | جرو الكريسماس المزيف (Puppy scam): صور جرو مسروقة من السوشيال + عربون، ثم رسوم القفص/الشحن/التأمين، والجرو غير موجود (BBB) — SCAM_FILES_v14 | محجوز — سكريبت أُرسل |
| 017 | وظيفة "المهام" (Task scam): رسالة "recruiter" تعرض عملًا من البيت بتقييم منتجات/لايكات → أول $50 حقيقية (طُعم) → "combo task" يجعل الرصيد سالبًا → "أودع كريبتو لفك أرباحك" → كل إيداع يفتح مهمة أخرى (FTC ديسمبر 2024) — هوك: "They paid you to like videos. Then you paid them... EVERYTHING." — النصيحة: الوظيفة الحقيقية لا تجعلك تدفع لتقبض. مشاهد: غرفة معيشة ليلية + هاتف فيد فيديوهات بقلب و+$0.50 + PAID TO LIKE VIDEOS، تطبيق البنك يُفرَّغ إلى $0.00 + EVERYTHING، شقة نهارية + رسالة من رقم مجهول تُضاء كلمة بكلمة + TEXT FROM A STRANGER، تطبيق RateRush (مخترع) TASKS 0/30 + إشعار +$50.00 + عملات + REAL MONEY، بطاقة ★ COMBO TASK ★ والرصيد → −$1,280 + ملصق Like/Save، محادثة Task Mentor + أرباح مقفلة $1,330 + عملة كريبتو، قفل يُفتح بعملة → COMBO TASK #2 $4,900 + YOU DEPOSITED $6,180 + ANOTHER TASK، worst part بإظلام وJoe جالس، غرفة حمراء: كشف The Hood + صنارة بورقة $50 + BAIT ثم رصيد $14,950 يتشوه + NEVER EXISTED، بطاقة A REAL JOB (THEY PAY YOU ✓ / YOU PAY THEM ✗) + درع + SEND THIS، loop "TONIGHT..." → الفيد. 34.0 ث، −14.7 LUFS، ذروة −1.9 — SCAM_FILES_v13 | جاهز |

## 13) بنك المواضيع (زوايا قوية غير مستهلكة — تحقق من الحقائق قبل الكتابة)
| الموضوع | فكرة الهوك |
|---|---|
| QR مزيف على عدادات الوقوف | "You park. You pay. And you just got robbed." |
| الخصم بدولار واحد = اختبار البطاقة | "A $1 charge you don't recognize isn't a mistake. It's a test." |
| ثلاث عائلات لنفس البيت المؤجر | "Three families showed up to move into the same house. All of them paid." |
| بائع التذاكر المزيف (حفلات/مباريات) | "Your tickets look real. So did the 40 other copies." |
