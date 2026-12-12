# Dispetcher malaka sinovi: o'rnatish

## 1. Firebase
1. console.firebase.google.com da yangi loyiha oching.
2. Authentication > Sign-in method: Email/Password ni yoqing.
3. Firestore Database yarating (production mode).
4. Firestore > Rules ga firestore.rules faylini to'liq qo'yib, Publish bosing.
5. Project settings > Your apps > Web: config qiymatlarini config.js ga yozing.

## 2. Birinchi admin
1. Authentication > Users > Add user: email admin@malaka.local, kuchli parol.
2. Yaratilgan User UID ni nusxalang.
3. Firestore > Start collection `users`, Document ID = shu UID, maydonlar (string):
   n = Admin, t = Andijon TPP, l = admin, role = admin

## 3. GitHub Pages
1. Yangi repo oching, shu fayllarni yuklang.
2. Settings > Pages > Deploy from a branch > main / root.
3. Firebase > Authentication > Settings > Authorized domains ga <username>.github.io ni qo'shing.

Ilovaga login `admin` va o'zingiz qo'ygan parol bilan kiring.

## Cheklovlar
- Bu sinov versiyasi. Maxfiy ma'lumot, obyekt videolari yoki haqiqiy xodim ma'lumotlarini rahbariyat va IT ruxsatisiz joylamang.
- Ball brauzerda hisoblanadi, to'g'ri javoblarni texnik bilimi bor xodim ko'rishi mumkin. Rasmiy attestatsiya uchun tekshiruv serverda bo'lishi kerak.
- YouTube "unlisted" havolasini bilgan har kim videoni ko'ra oladi.
- "Ruxsatni bekor qilish" xodimning kirishini yopadi. Loginni butunlay o'chirish Firebase Console > Authentication da qilinadi.
- Namunaviy savol va qo'llanmalarni mutaxassis tasdiqlashi kerak.
