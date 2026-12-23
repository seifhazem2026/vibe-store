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
