# CottonStress WebGIS — Jarqo‘rg‘on

Mustaqil, o‘zbek tilidagi statik monitoring dashboard. Google Earth Engine hisoblashni bir marta bajaradi; sayt esa eksport qilingan ma’lumotlarni o‘qiydi. GitHub Pages uchun server yoki maxfiy API kaliti kerak emas. Dastlabki paketda haqiqiy natijalar yo‘q: Asset yopiq bo‘lishi mumkin, GEE hisobingizda ruxsat bilan eksport qilish kerak.

## 1. Windows kompyuterida ishga tushirish

1. ZIP arxivni oching. Python 3.10+ o‘rnatilgan bo‘lsin (`python --version`). PowerShell yoki CMD ni `CottonStress_WebGIS` papkasida oching.
2. `python -m pip install -r tools/requirements.txt`
3. `python tools/export_gee.py --authenticate`
   - Google hisobingizga kirib, Earth Engine autentifikatsiyasini yakunlang. Loyiha `ee-teshaevnozim` Earth Engine uchun ro‘yxatdan o‘tgan va API yoqilgan bo‘lishi lozim.
   - Asset manzili oldindan sozlangan: `projects/ee-teshaevnozim/assets/Iran_project/Jarkurgan_Paxta`.
   - Birinchi sinov uchun `python tools/export_gee.py --authenticate --limit 1`. Keyin to‘liq mavsumni `python tools/export_gee.py` buyrug‘i bilan eksport qiling (sinov ma’lumotlari almashtiriladi).
4. `python -m http.server 8000`
5. Brauzerda `http://localhost:8000` ni oching. `index.html` faylini ikki marta bosib ochmang, chunki brauzer lokal JSON faylga kirishni bloklashi mumkin.

## 2. GitHub Pages

Yangi repository yarating (masalan `CottonStress-Jarkurgan`). Papkaning ichidagi `index.html`, `style.css`, `app.js`, `data/`, `README.md` fayllarini repository ildiziga joylang. Settings → Pages → Deploy from a branch → main → /(root) → Save. GitHub ko‘rsatgan URL orqali oching. `tools/` papkasini ham saqlash mumkin, lekin maxfiy autentifikatsiya fayllarini yuklamang. Ochiq repository ma’lumotlari hammaga ko‘rinadi: asset geometriyalarini e’lon qilish huquqini oldindan tekshiring. Sayt Leaflet CDN va Esri/OSM xaritalari uchun internet talab qiladi; ularsiz natija jadvali va grafiklar ishlashi mumkin. Basemap foydalanish shartlariga rioya qiling.

## 3. Hisoblash

- MOD11A2.061 LST: DN × 0.02 − 273.15 °C, 8 kunlik davr, QA: mandatory good va LST xatosi ≤2 K.
- MOD16A2.061 ET: DN × 0.1 / 8 mm/kun; ET_QC bit 0 = 0, manfiy qiymatlar chiqariladi; LST bilan aynan bir boshlanish sanasi.
- MOD13Q1.061 NDVI: DN × 0.0001; SummaryQA = 0; LST davri boshlanishini qamrab oladigan eng yaqin 16 kunlik kompozit. Bu retrospektiv tahlil; 8 kunlik mustaqil NDVI kuzatuvi emas.
- ET va NDVI o‘rtachalanib LST native gridiga keltiriladi. Normalizatsiya (LST 15–45 °C, ET 0–10 mm/kun, NDVI 0–1; clamp) va vaznlar 0.35/0.40/0.25 asl koddan saqlangan. Stress = 0.35 LSTn + 0.40(1−ETn) + 0.25(1−NDVIn).
- Sinflar: [0,.25), [.25,.5), [.5,.75), [.75,1]. Klasslar nearest-neighbor bilan ko‘rsatiladi; 70 m eksport gridi fazoviy aniqlikni oshirmaydi. Katta hudud bo‘lsa 32 MB cheklovi uchun avtomatik yiriklashtiriladi. GeoTIFF 5 band: LST, ET (mm/day), NDVI, stress, stress_class. CRS EPSG:32642 (Jarqo‘rg‘on).
- Har bir sana uchun uchta indikator birgalikda mavjud bo‘lgan piksellar ishlatiladi. O‘rtacha mavsum indeksi — har piksel uchun mavjud sanalarning teng vaznli o‘rtachasi, so‘ng sinflanadi; asl koddagi o‘rtacha sinfdan farq qiladi. Mavsumiy qamrov — kamida bir yaroqli kuzatuv mavjud bo‘lgan grid ulushi. Qamrov kam bo‘lsa talqin ehtiyotkorlik bilan qilinadi. Qatlamlar va statistika dala ichidagi grid markazlari bo‘yicha; alohida dala aniqligi yoki haqiqiy stress diagnostikasi emas. ET/PET, tuproq namligi, fenologiya va dala kuzatuvlari bilan validatsiya tavsiya etiladi. Vaznlar va chegaralar ekspert/empirik, tasdiqlangan ilmiy universal me’yor emas.
- 2025-yil aprel–oktabr: yakuniy sana eksklyuziv 1-noyabr. Monitoring sanasi kompozit boshlanishi, oxirgi davr 1-noyabrdan keyin yakunlanishi mumkin.
- `--year 2026` boshqa yil uchun ishlatilishi mumkin, ammo paxta konturlari o‘sha yilga mosligini tasdiqlang. Dastur mavjud assetni o‘zgartirmaydi. Original kod `tools/original_gee.js` ichida o‘zgarishsiz saqlangan.

## 4. Tekshiruv va cheklovlar

Python va JavaScript sintaksisi tekshirildi. GEE serverida haqiqiy hisoblash va asset ruxsati bu muhitda tekshirilmagan; lokal Google login kerak. Yirik/geometriyasi murakkab ROI uchun interaktiv yuklab olish limiti yoki GEE timeout yuz berishi mumkin; bunday holda `--scale 140` yoki `--scale 280` ishlating, yoxud batch Export workflow talab qilinadi. No-data bo‘lsa soxta nol yoki stress qiymati kiritilmaydi. GEE qo‘ng‘iroqlari ketma-ket bajariladi, takroran veb-saytdan hisoblash bajarilmaydi.

Rasmiy katalog: https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD11A2 ; https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD16A2 ; https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD13Q1 .
