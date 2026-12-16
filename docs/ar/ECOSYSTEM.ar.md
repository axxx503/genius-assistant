# فهرس المنظومة — المشاريع المفتوحة المصدر

[English](../../ECOSYSTEM.md) | **العربية**

يسرد هذا الفهرس الروابط الرسمية للمشاريع المفتوحة المصدر المعتمدة في المنظومة، ووظيفة كل مشروع ورخصته الأصلية:

---

## المشاريع الأساسية المفتوحة المصدر

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| ArtCraft Launcher / Suite | `storytold` | [craft-launcher](https://github.com/storytold/craft-launcher) | مشغّل حزمة التطبيقات الإبداعية ووسيط MCP | `MIT / Apache-2.0` |
| EffectCraft | `storytold` | [effectcraft](https://github.com/storytold/effectcraft) | تطبيق الموشن جرافيك والخدع البصرية والتركيب غير المدمر | `MIT / Apache-2.0` |
| ArtCraft Skills | `midasmatterhorn` | [artcraft-skills](https://github.com/midasmatterhorn/artcraft-skills) | مهارات متخصصة لتشغيل تطبيقات ArtCraft | `MIT` |
| Habibi-TTS | `SWivid` | [Habibi-TTS](https://github.com/SWivid/Habibi-TTS) | محرك النطق العربي الفصيح واللهجات | `MIT` (الكود)، `Apache-2.0` (MSA)، `CC-BY-NC-SA-4.0` (الموحد/السعودي/الإماراتي) |
| Qwen3-TTS Arabic | `VadzimBelski-ScienceSoft` | [Qwen3-TTS-streaming-arabic](https://github.com/VadzimBelski-ScienceSoft/Qwen3-TTS-streaming-arabic) | محرك النطق العربي والإنجليزي ثنائي اللغة | `Apache-2.0` |

---

## المؤثرات الصوتية ومزامنتها على الفريم (VO + SFX فقط دون موسيقى)

تضيف هذه السلسلة الثلاثية الاختيارية منظومة احترافية للمؤثرات الصوتية الحقيقية الآمنة للحقوق ومزامنتها بدقة على الفريم داخل طبقات EffectCraft غير المدمرة، مع الالتزام الصارم بقاعدة التعليق الصوتي والمؤثرات الصوتية فقط (VO + SFX) دون أي موسيقى خلفية:

1. **البحث عن مؤثرات آمنة الحقوق عبر Openverse API:** البحث المباشر عن مؤثرات صوتية برخصة المشاع العام (`CC0`) عبر الواجهة البرمجية (API) فقط دون تثبيت المستودع الضخم محلياً، لحماية فيديوهات المستخدمين من مطالبات الحقوق أو اشتراط ذكر المصدر على يوتيوب.
2. **فحص وتقييم واختيار أنظف صوت عبر Earshot (اختياري):** مقارنة وتقييم عدة مقاطع صوتية مرشحة لاختيار الأنسب للمشهد (أو توليد مؤثرات واجهة وفولي عند الحاجة).
3. **المزامنة الدقيقة على الفريم عبر Real SFX (مرجع اختياري):** ضبط موضع المؤثر الصوتي على فريم الحركة الدقيق فوق طبقات صوت مستقلة داخل EffectCraft (مع تكييف كامل لقاعدة VO + SFX فقط دون موسيقى).

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| Openverse Audio API (عبر API فقط) | `WordPress` | [openverse](https://github.com/WordPress/openverse) | البحث عبر الواجهة البرمجية فقط عن مؤثرات صوتية برخصة CC0 آمنة لحقوق يوتيوب دون استنساخ المستودع محلياً | `MIT` (الكود) / `CC0` (فلتر الصوت) |
| Earshot (اختياري) | `Leonxlnx` | [earshot](https://github.com/Leonxlnx/earshot) | فحص وتقييم ومقارنة المقاطع الصوتية لاختيار الأنسب للمشهد (الإضافة الاختيارية listen تستخدم نماذج CLAP و AudioSet محلية) | `MIT` |
| Clipwing Real SFX (مرجع اختياري) | `Clipwing` | [skills/real-sfx](https://github.com/Clipwing/skills/tree/main/skills/real-sfx) | مرجع خارجي لمزامنة المؤثرات الصوتية على الفريم بدقة (مُكيّف لقاعدة VO + SFX فقط دون موسيقى) | بدون ملف رخصة صريح (راجع شروط المصدر؛ حزمة uisfx المرفقة `CC0`) |

---

## تحليل الانتشار وتقييم المحتوى والاحتفاظ بالمشاهد (اختياري)

يدمج تقييم الإيقاع البصري والصوتي للفيديو مع تحليل قوة الهوك والسكربت والعنوان قبل المونتاج أو النشر:

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| AI Virality Predictor (اختياري) | `123angmish` | [ai-virality-predictor](https://github.com/123angmish/ai-virality-predictor) | تحليل بصري وصوتي بالرؤية الحاسوبية وتعلم الآلة لقياس قوة الهوك وسرعة القطع وملاءمة الشورتس والريلز | `MIT` |
| AI Viral Prediction Tool (مرجع اختياري) | `danilobatson` | [ai-viral-prediction-tool](https://github.com/danilobatson/ai-viral-prediction-tool) | أداة تحليل سيكولوجية المحتوى ومؤشرات التفاعل (تشغيلها المستقل يطلب مفتاح Gemini ومفتاح LunarCrush اختيارياً) | بدون ملف رخصة صريح (راجع شروط المصدر) |

---

## الوحدات الاختيارية والمراجع الإضافية

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| Bang Motion (اختياري) | `bangtutorial` | [bang-motion](https://github.com/bangtutorial/bang-motion) | محرك موشن ويب برمجي بـ HTML و CSS و GSAP و Three.js | `MIT` |
| Claude Drawing Skill (اختياري) | `cloveric` | [claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) | أداة رسم توضيحي برمجية بـ Python و Pillow | `MIT` |
| Baidu Unlimited-SVG (اختياري) | `baidu` | [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | أداة مكملة بعد التوليد البصري لتحويل الصور النقطية (PNG/JPG) والشعارات والأيقونات إلى ملفات فيكتور SVG نظيفة قابلة للتكبير والتحريك داخل EffectCraft و Bang Motion (وليست بديلاً كاملاً عن أدوات توليد الصور) | `MIT` |
| Rigby2D (اختياري) | `jaisurya-dev-art` | [rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | تحريك عظمي ثنائي الأبعاد للشخصيات والعناصر (AutoRig من PSD/SVG، تدوير 2.5D، فيزياء، مزامنة شفاه، وخادم MCP) مع تصدير WebM شفاف أو PNG لطبقات EffectCraft المستقلة | `MIT OR Apache-2.0` |
| مكتبة explainer-video (مرجع) | مجتمع GitHub | [explainer-video](https://github.com/topics/explainer-video) | فهرس مشاريع الفيديو التوضيحي مفتوحة المصدر | رخص متعددة |

---

## محور Nano Banana / Nano Banana Pro وصناعة البرومبتات (اختياري)

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| Awesome Nano Banana Pro Prompts | `YouMind-OpenLab` | [awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | مكتبة تضم أكثر من 10,000 برومبت مع معاينات بصرية بـ 16 لغة | راجع ملف `LICENSE` بالمصدر |
| Awesome NanoBanana Pro Guide | `ZeroLu` | [awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro) | دليل هندسة برومبتات وأمثلة عملية لـ Nano Banana Pro | `MIT` |
| Nano Banana Pro Prompts Recommend | `YouMind-OpenLab` | [nano-banana-pro-prompts-recommend-skill](https://github.com/YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill) | مهارة ذكية لترشيح أنسب برومبت من مكتبة 10,000+ برومبت | بدون ملف رخصة صريح |
| NB3 Pixel Character Craft | `cayden970207` | [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | توليد سبرايت وشخصيات بيكسل 2D بـ 12 نمطاً وتجهيز IK | راجع ملف `LICENSE` بالمصدر |
| TerraBanana | `xikhar` | [terrabanana](https://github.com/xikhar/terrabanana) | تحويل مخططات 2D المرسومة إلى تضاريس وبيئات 3D في المتصفح | بدون ملف رخصة صريح |
| Nano Banana 3 Live2D Rig | `fanhhh1103` | [nano-banana-3-live2d-rig](https://github.com/fanhhh1103/nano-banana-3-live2d-rig) | عارض WebGL2 Live2D ومستخرج 25 طبقة RGBA متكامل مع PhotoCraft وRigby2D | `MIT` |
| Nano Banana Render | `Kovname` | [nano-banana-render](https://github.com/Kovname/nano-banana-render) | محرك ريندر سحابي لـ Blender 4.5–5.2 حتى دقة 8K بدون استهلاك VRAM | `GPL-3.0` |
| NanoBanana PPT Skills | `op7418` | [NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | توليد شرائح عروض تقديمية وفيديوهات بانتقالات ذكية | بدون ملف رخصة صريح |
| RedInk | `HisMax` | [RedInk](https://github.com/HisMax/RedInk) | توليد بطاقات وكاروسيل صور ونصوص من جملة واحدة عبر Nano Banana Pro | راجع ملف `LICENSE` بالمصدر |
| Oneshot Hero Landing Pages | `nroadley` | [Creating-Oneshot-Hero-Landing-Pages](https://github.com/nroadley/Creating-Oneshot-Hero-Landing-Pages) | مهارة Antigravity لبناء صفحات هبوط تفاعلية بخلفيات فيديو وبارالاكس | `MIT` |
| StoryGen-Atelier | `0xsline` | [StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier) | استوديو ستوري بورد ومقاطع انتقال تغذي FilmCraft وEffectCraft | `Apache-2.0` |
| Visual Skills | `smixs` | [visual-skills](https://github.com/smixs/visual-skills) | مهارات إخراج سينمائي (تقطيع، كادرات، ومونتاج) وصياغة برومبتات دقيقة | `CC-BY-4.0` |

---

## مهارات الوكلاء والحلقات التكرارية والرسوم المعرفية (اختياري)

| المشروع | المطور / المصدر | الرابط الرسمي | الوظيفة العملية | الرخصة |
| :--- | :--- | :--- | :--- | :--- |
| Graphify | `Graphify-Labs` | [graphify](https://github.com/Graphify-Labs/graphify) | تحويل المشاريع والملفات والـ PDF إلى رسم بياني معرفي قابل للاستعلام | `Apache-2.0` |
| Addy Osmani Agent Skills | `addyosmani` | [agent-skills](https://github.com/addyosmani/agent-skills) | مهارات هندسة برمجية للوكلاء في التخطيط والتحقق المنضبط | `MIT` |
| Ralph Loop Extension | `gemini-cli-extensions` | [ralph](https://github.com/gemini-cli-extensions/ralph) | حلقات تكرارية منضبطة للتحسين الذاتي والتصحيح التدريجي | `Apache-2.0` |
| Antigravity Sample Skills | `rominirani` | [antigravity-skills](https://github.com/rominirani/antigravity-skills) | مجموعة مهارات مرجعية وأنماط أتمتة لـ Google Antigravity | بدون ملف رخصة صريح |
