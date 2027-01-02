# mishwar-assets — أصول جرافيك وصوت للعبة «مشوار»

حزمة أصول جاهزة للسحب في مشروع اللعبة (Three.js). مفيش أي كود هنا، ملفات أصول بس.

## المحتويات

```
mishwar-assets/
  textures/        52 ملف (24.7 MB) — 13 خامة × 4 maps (albedo, normal, roughness, ao)
                   2048 للواجهات اللي اللاعب بيشوفها قريب، 1024 للأرضيات والأسفلت والباقي
  hdri/             3 ملف (12.8 MB) — سماء نهار صافي، نهار غايم، غروب (Radiance .hdr 2k)
  audio/ambience/   7 ملف (3.0 MB) — أصوات شارع looping، mp3 160 kbps، peak -12 dBFS
  manifest.json     بيانات كل ملف (النوع، السطح، الأبعاد/المدة، الحجم، الترخيص، المصدر، المؤلف)
  CREDITS.md        نسب المصادر والتراخيص + نص جاهز لشاشة الـcredits
```

الإجمالي: **40.4 MB** في 62 ملف.

## الخامات وسطح كل واحدة في اللعبة

| Material | `use` | الدقة | الملفات | الاستخدام |
|---|---|---|---|---|
| `asphalt` | `road` | 1k | 4 | road surface (dirty asphalt) |
| `plaster_beige` | `facade` | 2k | 4 | plain beige plaster facade (4:1 wall strip) |
| `wood_painted_blue` | `balcony` | 1k | 4 | balcony doors, wooden shutters, kiosks |
| `plaster_blue` | `facade` | 2k | 4 | weathered blue-grey plaster facade |
| `brick_red` | `facade` | 2k | 4 | bare red brick facade / boundary walls |
| `block_wall` | `facade` | 1k | 4 | bare breeze-block / unfinished building walls |
| `sidewalk_pavers` | `pavement` | 1k | 4 | sidewalk pavers, gutters, forecourts |
| `sidewalk_tiles` | `pavement` | 1k | 4 | sidewalk / pavement tiles |
| `brick_painted` | `facade` | 1k | 4 | blue painted brick facade |
| `metal_shutter` | `shopfront` | 1k | 4 | shop shutters / rolling metal doors |
| `plaster_painted` | `facade` | 2k | 4 | painted plaster facade |
| `plaster_peeling` | `facade` | 2k | 4 | old peeling paint over plaster (salmon/red) |
| `facade_tiles` | `facade` | 1k | 4 | glazed tile cladding on building facades |

كل خامة لها 4 ملفات بنفس الاسم: `_albedo_2k.jpg` أو `_albedo_1k.jpg` و`_normal_…` (OpenGL +Y) و`_roughness_…` و`_ao_…`.
حقل `use` في `manifest.json` هو اللي يقول الملف يتحط على أنهي سطح: `facade` / `pavement` / `road` / `balcony` / `shopfront`.

## التحميل في three.js

```js
import { MeshStandardMaterial, TextureLoader, RepeatWrapping, SRGBColorSpace } from 'three';
const L = new TextureLoader().setPath('mishwar-assets/textures/');
const load = (f, srgb) => {
  const t = L.load(f);
  t.wrapS = t.wrapT = RepeatWrapping;
  t.anisotropy = 8;                       // important: keeps facades sharp at grazing angles
  if (srgb) t.colorSpace = SRGBColorSpace; // albedo only
  return t;
};
const mat = new MeshStandardMaterial({
  map:         load('peeling_painted_wall_albedo_2k.jpg', true),
  normalMap:   load('peeling_painted_wall_normal_2k.jpg'),
  roughnessMap:load('peeling_painted_wall_roughness_2k.jpg'),
  aoMap:       load('peeling_painted_wall_ao_2k.jpg'),
  aoMapIntensity: 1.0,                    // 1.6-2.0 if the facade still looks flat
  metalness: 0.0,
  roughness: 1.0                          // the roughness map multiplies this
});
// aoMap in three.js samples uv2: mesh.geometry.setAttribute('uv2', mesh.geometry.attributes.uv)
```

## سماء HDRI

```js
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';
import { PMREMGenerator } from 'three';
const pmrem = new PMREMGenerator(renderer);
new RGBELoader().load('mishwar-assets/hdri/kloofendal_43d_clear_puresky_2k.hdr', (hdr) => {
  const env = pmrem.fromEquirectangular(hdr).texture;
  scene.environment = env;     // lights every PBR material
  scene.background  = env;     // or scene.backgroundBlurriness = 0.3 for a softer sky
  hdr.dispose();
});
```
السماوات الثلاث: `kloofendal_43d_clear_puresky` (نهار صافي) · `kloofendal_overcast_puresky` (نهار غايم) · `kloppenheim_06_puresky` (غروب).

## الأصوات

كل ملف مقصوص 10–30 ثانية، آخره متشابك مع أوله (crossfade متساوي القدرة) فالتكرار من غير قطع مسموع،
وكل ملف متظبط على **-12 dBFS peak**. المستوى النهائي لكل ملف في `manifest.json` (`peak_dbfs`).

```js
const buf = await fetch('mishwar-assets/audio/ambience/street_traffic_hum.mp3')
  .then(r => r.arrayBuffer()).then(a => ctx.decodeAudioData(a));
const src = ctx.createBufferSource(); src.buffer = buf; src.loop = true;
const g = ctx.createGain(); g.gain.value = 0.25;  // bed layer sits low; event layers higher
src.connect(g).connect(ctx.destination); src.start();
```

| الملف | الوصف | المدة | Peak |
|---|---|---|---|
| `street_vendor_calling.mp3` | street vendor calling out (bazaar/market feel) | 13.4 s | -12.4 dBFS |
| `adhan_distant.mp3` | distant call to prayer (Cairo, Al-Azhar park recording) | 26.0 s | -12.5 dBFS |
| `dogs_barking_distant.mp3` | distant dog barking | 15.5 s | -12.5 dBFS |
| `kids_playing_street.mp3` | kids playing in the street | 25.0 s | -12.5 dBFS |
| `car_horns_distant.mp3` | distant car horns | 16.5 s | -12.6 dBFS |
| `street_traffic_hum.mp3` | general street / traffic hum bed | 30.0 s | -12.5 dBFS |
| `rain_street.mp3` | rain with wet traffic | 30.0 s | -12.2 dBFS |

## ملاحظات
- الخامات كلها PBR وtileable من Poly Haven. 2048 على الأسطح اللي بتتقري من قريب (الواجهات والطوب)، و1024 على الأسفلت والبلاط والبلوك والتكسيات والبلكونات والشبّاك المعدني.
- `beige_wall_002` نسبة 4:1 (شريط حائط) — اكررها أفقيًا على واجهة الدور.
- الشبابيك والبلكونات نفسها geometry في الموديل، مفيش أطلس مرسوم.
- مفيش ملفات كود ولا تعديل على أي حاجة تانية في الريبو.
- الترخيص CC0 لكل الملفات: تعديل وإعادة توزيع مسموح. التفاصيل في `CREDITS.md`.
