# أدوات عمل موديلات 3D للألعاب

كل حاجة هنا بتتفتح من المتصفح، من الموبايل، من غير ما تنزّل أي برنامج.

**محتاج حاجة واحدة بس:** حساب مجاني على [Hugging Face](https://huggingface.co). الأدوات تحت بتشغّل الموديلات على سيرفراتها هي، فلازم تكون داخل بحسابك عشان تشتغل.

---

## الطريق كله في ٤ خطوات

صورة ← موديل 3D ← هيكل عظمى (rig) ← حركات ← ملف GLB يدخل اللعبة.

1. **صورة لموديل:** ترفع صورة للشخص أو الحيوان أو الحاجة، ترجعلك مجسم ملوّن.
2. **التحريك (rig):** الأداة تعمل عظام للجسم وتوزّع الجلد عليها، فيبقى المجسم قادر يتحرك.
3. **الحركات:** تجيب حركة جاهزة (جري، مشي، نطة) وتتلبّس على العظام.
4. **التصدير:** GLB أو glTF، والحركات تكون متخزنة جوه الملف نفسه (animation clips). أي لعبة في المتصفح بتقرا glTF بتشغّل الحركة على طول.

**درس مهم:** موديل الشيتا اللي جالك كان أصلاً جواه هيكل عظمى و١١ حركة جاهزة، والمشكلة مكانت في الموديل خالص. المشكلة كانت في محرك اللعبة القديم (three.js نسخة ٢٠١٣) اللي مابيفهمش صيغة glTF من الأساس. قبل ما تتعب في موديل جديد، اتأكد إن محرك اللعبة بيقرا glTF.

---

## ١ - من صورة لموديل 3D

- **[Open3D](https://github.com/isl-org/Open3D)** · مفتوح المصدر · لتخفيف الموديل قبل اللعبة: يقلّل عدد المثلثات، ينضّف الميش، يظبط المحاور والحجم، ويصدّر GLB نضيف. محتاج كمبيوتر عليه Python، مش من الموبايل؛ Instinct هو اللي هيشغّلهولك.
- **[Stable Fast 3D](https://huggingface.co/spaces/stabilityai/stable-fast-3d)** · مجاني · محتاج حساب HF · أسرع وأسهل واحد، وبيطلع خامات جاهزة للألعاب. الريبو: [fork](https://github.com/mohamedAlaa883/stable-fast-3d)
- **[TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2)** · مجاني · تفاصيل أنضف، وأبطأ شوية من اللي فوق. الريبو: [fork](https://github.com/mohamedAlaa883/TRELLIS)
- **[Hunyuan3D-2](https://huggingface.co/spaces/tencent/Hunyuan3D-2)** · مجاني · أحسن في المجسمات المعقدة. الريبو: [fork](https://github.com/mohamedAlaa883/Hunyuan3D-2)
- **[InstantMesh](https://huggingface.co/spaces/TencentARC/InstantMesh)** · مجاني · كويس في الأشكال الصلبة والحاجات اللي زي العربيات. الريبو: [fork](https://github.com/mohamedAlaa883/InstantMesh)
- **TripoSR** · [الريبو](https://github.com/VAST-AI-Research/TripoSR) · قديم، والنسخة اللي في المتصفح واقفة دلوقتي. استخدم Stable Fast 3D بدله.

## ٢ - التحريك (rig)

- **[SkinTokens](https://huggingface.co/spaces/VAST-AI/SkinTokens)** · مجاني · شغال دلوقتي · ده اللي بيعمل العظام فعلاً، وهو النسخة الأحدث من UniRig. الريبو: [fork](https://github.com/mohamedAlaa883/SkinTokens)
- **[Image to Rigged 3D](https://huggingface.co/spaces/JSCPPProgrammer/image-to-rigged-3d)** · مجاني · الأسرع: تحط صورة، تاخد GLB متحرك جاهز. بيستخدم TRELLIS.2 و SkinTokens مع بعض.
- **UniRig** · [الريبو](https://github.com/mohamedAlaa883/UniRig) · مجاني · النسخ اللي في المتصفح كلها واقفة دلوقتي، فالريبو هنا مرجع كامل لو حبيت تشغّله على جهاز بعدين.

## ٣ - حركات وموديلات جاهزة

- **[Mixamo](https://www.mixamo.com)** · مجاني بحساب Adobe · مكتبة حركات بشرية كبيرة، بتنزّل FBX أو GLB وبتلزّق الحركة على موديلك.
- **[Quaternius](https://quaternius.com)** · مجاني CC0 · شخصيات وحيوانات متحركة وجاهزة، تنزيل مباشر بدون حساب.
- **[Kenney](https://kenney.nl/assets)** · مجاني CC0 · نفس الفكرة، ستايل بسيط وخفيف على الموبايل.
- **[Sketchfab](https://sketchfab.com/3d-models?features=downloadable)** · محتاج حساب مجاني عشان تنزّل · من فلتر License اختار CC0 أو CC Attribution.
- **[Polyfork](https://github.com/lucas-martinic/polyfork-catalog)** · مجاني من غير حساب · مكتبة موديلات 3D بصيغة GLB جاهزة للويب.

## ٤ - حاجة بفلوس (مش مجانية)

- **[Mint.gg](https://mint.gg)** · بيبدأ من ٢٠ دولار في الشهر · بيطلع GLB نضيف، بس مدفوع ومش محتاجينه دلوقتي.

---

## ملاحظات سريعة

- كل اللي فوق مجاني بالكامل، ومفيش أي مفتاح API تدفع فيه.
- السبيسات المجانية بتعمل طابور وقت الزحمة، استنى دورك ومتقفلش الصفحة.
- الموديلات من Quaternius و Kenney ترخيصها CC0، يعني اعمل بيها اللي انت عايزه. موديلات Sketchfab حسب ترخيص كل موديل: CC0 حر، و CC BY لازم تكتب اسم صاحبه.
- محرك اللعبة لازم يكون نسخة حديثة من three.js عشان يقرا glTF ويشغّل الحركات.
