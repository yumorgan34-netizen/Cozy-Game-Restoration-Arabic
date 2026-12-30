<div dir="rtl" align="center">

# تعريب Cozy Game Restoration — ترميم الألعاب المريحة

تعريب عربي كامل لِـ **Cozy Game Restoration** (Steam AppID 3581230): القوائم والواجهة والمهام والقصة وأسماء وأوصاف الأغراض والأثاث والأدوات والإنجازات بالعربية، مع تشكيل عربي وترتيب بصري (RTL) وخط عربي داخل واجهة اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Cozy-Game-Restoration-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.0**](https://github.com/yumorgan34-netizen/Cozy-Game-Restoration-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Cozy-Game-Restoration-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Cozy-Game-Restoration-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**Cozy Game Restoration** لعبة محاكاة هادئة عن ترميم خراطيش ألعاب قديمة وإعادتها إلى الحياة. يعرّب هذا المشروع نصوصها إلى العربية الفصحى: القوائم الرئيسية، الإعدادات، المهام، القصة، أسماء وأوصاف الأغراض والأثاث والأدوات، والخيارات.

| | |
|---|---|
| **اللعبة** | Cozy Game Restoration |
| **المعرّف على Steam** | [3581230](https://store.steampowered.com/app/3581230) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity 2022.3.62f3 (Mono) |
| **الإصدار** | v1.0.0 — 2026-12-30 |
| **نصوص معرّبة** | 2,723 نصًا (1,989 قوائم وواجهة · 364 وصف عنصر · 320 مهمة · 26 خيارًا · 24 نصًا عامًا) |
| **حجم حزمة ZIP** | 37.7 م.ب (39,490,950 بايت) |
| **صيغة التوزيع** | لانشر مستقل `CozyGameRestorationArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات ورسائل اللعب.
- المهام والقصة وأسماء وأوصاف الأغراض والأثاث والأدوات والخيارات.
- **رقعة جدول الترجمة** (`localization-string-tables-english(en)_assets_all.bundle`) و10 ملفات بيانات JSON في `StreamingAssets` (قواعد اللعب والأثاث والمهام والإنجازات والأدوات...): 1,561 مدخلًا عربيًا مطبَّقًا ومتحققًا (974 منها في حقول JSON).
- **تشكيل عربي وترتيب بصري (RTL) داخل المحرك:** إضافة `TMLArabic.dll` النهائية (39,936 بايت، SHA-256 `5b3de105aa0a6cbc…`) مع BepInEx 5 وHarmonyX وخريطة `tml_arabic.tsv` (118,742 بايت) للنصوص المتبقية، مع خط عربي من خطوط النظام (Tahoma) وقت التشغيل دون تضمين ملفات خطوط.
- **إصلاحات العرض في الملحق النهائي:** أطلس خط TMP ديناميكي 2048×2048 متعدد الأطلسات (sampling 64) بدل الأطلس الافتراضي الممتلئ، خط `UI.Text` قديم منفصل بحجم 28 (إصلاح الهاء الوسطى في «المهمة»)، fallback لعرض التلميحات وتصغير السطر الواحد، إزالة الفحص الدوري Tick/LateUpdate الذي كان يفسد الحوارات، وإصلاح `NullReferenceException` في `TMP_Localisation.SetTemplate` عبر Harmony prefix.
- **لانشر عربي مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية من كل ملف أصلي، يثبّت التعريب، ويزيله بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## قبل التثبيت

- نسخة أصلية من **Cozy Game Restoration** على Steam (رقم اللعبة 3581230) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `Cozy_Game_Restoration_ar_v1.0.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `CozyGameRestorationArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
CozyGameRestorationArabic.exe --check     --game "مسار مجلد اللعبة"
CozyGameRestorationArabic.exe --install   --game "مسار مجلد اللعبة"
CozyGameRestorationArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية من النسخة الاحتياطية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile Cozy_Game_Restoration_ar_v1.0.0.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `cddd97e44c1f324ec5c78401daf8debe724728451e95429fd8d54c2ab732f9a1`

## ملاحظات

- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- بعض المعرّفات التقنية وقيم الحقول الداخلية تبقى كما هي لأنها لا تُترجم.

## الحقوق

- **اللعبة:** Cozy Game Restoration — تطوير ونشر Parasol Corp — جميع الحقوق لأصحابها ومطوّريها وناشريها.
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Cozy Game Restoration** (Steam AppID 3581230, Windows, Unity 2022.3 Mono): menus, UI, quests, story, item/furniture/tool names and descriptions and achievements — 2,723 strings translated into Modern Standard Arabic (1,989 UI/menu, 364 item descriptions, 320 quests, 26 choices, 24 general). The patch updates the Unity Localization English string-table bundle and 10 StreamingAssets JSON databases (1,561 Arabic entries verified) and ships the final BepInEx 5 / HarmonyX runtime plugin (`TMLArabic.dll`, 39,936 bytes) with a TSV map (118,742 bytes) for runtime strings, applying Arabic shaping, RTL visual ordering and an OS Arabic font (Tahoma), including a 2048×2048 multi-atlas dynamic TMP font (sampling 64), a separate 28pt legacy UI font, tooltip width fallback, no periodic Tick, and a Harmony prefix fixing the TMP_Localisation.SetTemplate NRE. A standalone Arabic launcher (`CozyGameRestorationArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
