# Vector Strike — source, build and tests

لعبة الطيران «Vector Strike» (أندرويد، WebView + three.js). الكود كله أصلي: مفيش أي أصول أو أصوات من أي لعبة تانية، وكل الأصوات متولدة برمجياً (`audio.py` / `tools/make-audio.py`).

**آخر نسخة اترفعت على المتجر:** 1.8.2 (versionCode 20) — `vectorstrike-1.8.2.apk`، 1,309,696 بايت، sha256 `76064fb2e722f7ca0ce17ee9eb458b1364dd5241368570f5d10566f7974fd810`.
المتجر: https://github.com/seifhazem2026/vibe-store — الكتالوج `catalog.json`.

## المحتويات
```
game/                     تطبيق الويب اللي بيتحط جوه الـAPK
  index.html              كل الواجهة (HTML + CSS) بالعربي RTL، وفي زر تبديل لغة
  js/                     ui.js (نقطة الدخول) · game.js (الفيزياء والقتال) ·
                          world.js (العالم) · cockpit.js/cockpit2d.js (الكابينة) · data.js (النصوص والبيانات)
  vendor/                 three.js r169 + BufferGeometryUtils (محليين، مفيش CDN)
  audio/ , img/           أصول متولدة في المستودع
  bundle.js               ناتج الحزم — **بيتعاد بناؤه، متعدّلوش بإيدك**
src/ , tools/             سكربتات توليد/معاينة مساعدة
vectorstrike-android/
  app/AndroidManifest.xml , app/java/... , app/res/
  build.sh                بناء APK من غير Gradle
tests/                    اختبارات Puppeteer (61 ملف) — كلها بتشتغل على نفس صفحات اللعبة
REALISM.md                قائمة المطلوب/المتحقق منه
```

## البناء
```bash
# 1) أدوات Node
npm i                     # esbuild + puppeteer-core (three موجود في game/vendor)

# 2) إعادة بناء الحزمة (كل تعديل في game/js محتاج الخطوة دي)
./node_modules/.bin/esbuild game/js/ui.js --bundle --format=iife --target=es2018 \
  --alias:three=./vendor/three.module.js \
  --alias:three/addons/utils/BufferGeometryUtils.js=./vendor/addons/utils/BufferGeometryUtils.js \
  --outfile=game/bundle.js

# 3) APK (محتاج Android SDK build-tools 34 + platform android-34 + JDK 17)
export KSPASS='<keystore password>'
bash vectorstrike-android/build.sh
# الناتج: /workspace/vectorstrike-android/VectorStrike.apk
```
`build.sh` بيقرأ SDK من `/workspace/sdk/sdkroot` — عدّل المتغير `SDK` لو المسار مختلف.

### التوقيع (مهم)
- الـkeystore **مش مرفوع هنا** لأنه مفتاح توقيع: اللي ياخده يقدر ينشر تحديثات باسم سيف.
- مكانه على جهاز الوكيل: `/workspace/vectorstrike-android/vectorstrike.keystore`، alias `vectorstrike`، والباسورد بيتقرأ من متغير `KSPASS` (مش مكتوب في الملف).
- **كل تحديث لازم يتوقّع بنفس المفتاح**، وإلا أندرويد يرفض التحديث. لو المفتاح ضاع، لازم يتعمل حساب/تطبيق جديد.

## الاختبارات
الاختبارات بتفتح اللعبة في Chrome headless (puppeteer-core) على مقاس 390×1612، وبتقرأ حالة اللعبة من `window.__game`. مثال:
```bash
node tests/test-flow182.mjs      # التدفق المتصل: واقفة على المدرج → إقلاع → قتال (أهم اختبار)
node tests/test-roll.mjs         # الرول: أقصى زاوية، الرجوع للمستوى
node tests/test-rear.mjs         # تحذير «ورا» — لازم يبقى نادر وبحقه
node tests/test-engage.mjs       # الأعداء مش بيهربوا + الآلي مش بيلف ورا هدف
node tests/test-park.mjs         # واقفة لحد «إقلاع»
node tests/test-hud2.mjs         # تراكب الأزرار على ٣٦٠/٣٩٠/٥٤٠
```
نصيحة: الاختبارات اللي بتستخدم `pg.tap('#id')` هي الوحيدة اللي بتختبر اللمس الحقيقي؛ الأحداث الاصطناعية (`dispatchEvent(new TouchEvent(...))`) بتعدّي حتى لو الزرار `pointer-events:none` — وده اللي خبّى باج زرار «إقلاع» في 1.8.1.

## قواعد ثابتة (من سيف)
1. العربي افتراضي، RTL، ومفيش أي ليبل إنجليزي في الواجهة العربية.
2. كل حاجة أصلية ومتولدة جوه المستودع.
3. مفيش نسخ جزئية: تعديل واحد مجمّع، اختبار كل بند، وبعدين رفع واحد على المتجر مع تحديث `catalog.json` (version, versionCode, apk_url, sha256, screenshots) في نفس اليوم.
4. الأعداء بيهاجموا من قدام بس؛ مفيش هروب ولا orbit ولا تحذير «ورا» من غير تهديد حقيقي.
5. الطيارة واقفة على المدرج لحد ما اللاعب يدوس «إقلاع».

---

## حاجات مش مكتوبة في الكود (اقراها قبل أي شغل)

**١) نسخة الإصدار بتتغير في ٣ أماكن — كلهم لازم يتغيروا مع بعض:**
- `vectorstrike-android/app/AndroidManifest.xml` → `versionCode` (+1 كل نشرة) و`versionName`
- `game/js/data.js` → `APP_VERSION`
- `game/index.html` → `<div class="verline" id="verline">الإصدار X.Y.Z</div>`
وبعدها لازم تعيد بناء الحزمة والـAPK، وتتأكد إن الـAPK فيه النسخة الجديدة:
`unzip -p vectorstrike-1.8.3.apk assets/game/index.html | grep verline`

**٢) الـbundle اللي في الريبو ممكن يكون أقدم من المصدر.** المرجع النهائي هو آخر أرشيف (`vs-src-183.tar.gz` = 1.8.3). دايماً أعِد بناء `game/bundle.js` من `game/js` قبل بناء الـAPK، وإلا الـAPK هيطلع بالكود القديم من غير أي رسالة خطأ.

**٣) التوقيع:** الـkeystore في ريبو خاص `vectorstrike-signing` (alias `vectorstrike`)، الباسورد في الـvault باسم «Vector Strike signing key». انسخه لـ`/workspace/vectorstrike-android/vectorstrike.keystore` و`export KSPASS=...` قبل البناء. **مفتاح جديد = التحديثات تترفض على أجهزة اللاعبين.**

**٤) خطوات النشر على المتجر (اتجربت وبتشتغل):**
1. صفحة ريليز جديدة: `https://github.com/seifhazem2026/vibe-store/releases/new?tag=vectorstrike-vX.Y.Z&title=...` → اكتب الوصف → ارفع الـAPK من «Attach binaries» → «Publish release».
2. **باينري واحد بس في كل تحميل صفحة.** لو رفعت اتنين في نفس الصفحة، التاني بيفشل. ولو أعدت رفع نفس الاسم، GitHub بيسميه `name.N.apk` — أعِد تسميته من خانة «Change this file's name» قبل «Update release».
3. لو رفع الباينري رجّع `HTTP 400` عند الحفظ أو «Upload failed»: بدّل إعداد المتصفح (config-c → config-b نجح فعلاً في ١.٨.٣) وارفع تاني.
4. الكتالوج: **متستخدمش صفحة `/upload`** — بتسمي الملف `catalog (2).json` وساعتها الكتالوج الحقيقي مبيتحدثش. الطريقة الشغالة: `https://github.com/seifhazem2026/vibe-store/edit/main/catalog.json` → استبدل المحتوى كله → «Commit changes...» → «Commit changes» في الديالوج.
5. تحقق دايماً من `https://api.github.com/repos/seifhazem2026/vibe-store/contents/catalog.json?ref=main&cb=<عشوائي>` (base64) — `raw.githubusercontent` بيفضل متخزن دقايق وبيديك نسخة قديمة.
6. تأكد إن `sha256` في الكتالوج = `digest` بتاع الأصل في `https://api.github.com/repos/seifhazem2026/vibe-store/releases/tags/<tag>`.

**٥) الصور:** لازم تتحدث مع كل نشرة (الكتالوج بياخد أول صور من آخر ريليز). الصور بتترفع كأصول على الريليز، مش في الريبو.

**٦) اختبار اللمس:** الاختبارات اللي بتستخدم `pg.tap('#id')` هي اللي بتختبر لمس حقيقي. الأحداث الاصطناعية (`dispatchEvent(new TouchEvent(...))`) بتعدّي حتى لو الزرار `pointer-events:none` — ده اللي خبّى باج زرار «إقلاع» في ١.٨.١.

**٧) الاختبار على الأصول المنشورة مش على السورس:**
```bash
unzip -q vectorstrike-X.Y.Z.apk 'assets/game/*' -d /tmp/apkX
# وبعدين شغّل الاختبار على /tmp/apkX/assets/game بدل مجلد السورس
```
