# EcoKids — Repozitoriya tahlili

## Umumiy tavsif

EcoKids — bolalarga ekologiya va tabiatni asrashni o‘yinlar, viktorinalar va ma’lumotli maqolalar orqali o‘rgatishga mo‘ljallangan veb-ilova.

Asosiy kod `little-eco-explorers/` katalogida joylashgan. Repo ildizidagi `README.md` esa berilgan aniq loyiha tavsifidan o‘lcham jihatidan kichik va buzilgan matndan iborat.

## Texnologik stack

- **Til:** asosan TypeScript/TSX
- **Frontend:** React 18
- **Build vositasi:** Vite 5
- **CSS:** Tailwind CSS
- **UI:** shadcn/ui va Radix UI
- **Routing:** React Router 6
- **Ma’lumotlar:** TanStack Query
- **Backend/BaaS:** Supabase
- **3D:** Three.js va GLTFLoader
- **PWA:** `vite-plugin-pwa`
- **Ishga tushirish porti:** `8080`
- **Deploy:** Vercel sozlamalari mavjud

## Loyiha tuzilishi

```text
little-eco-explorers/
├── src/
│   ├── pages/          Ommaviy sahifalar, o‘yinlar va admin sahifalari
│   ├── components/     UI, layout va bosh sahifa komponentlari
│   ├── data/           Maqolalar, viktorinalar va o‘yin ma’lumotlari
│   ├── i18n/           Ko‘p tilli matnlar
│   ├── admin/          Admin sessiyasi va himoyalangan marshrutlar
│   ├── contexts/       Foydalanuvchi autentifikatsiyasi
│   ├── hooks/          Supabase, localStorage va progress hook’lari
│   └── lib/            Supabase client va yordamchi kod
├── public/models/       Three.js uchun 3D GLTF daraxt modellari
├── schema.sql           Supabase jadval va RLS sxemasi
├── package.json         Script va dependency’lar
├── vite.config.ts       Vite, PWA va alias sozlamalari
└── vercel.json          SPA yo‘naltirish sozlamalari
```

## Arxitektura

`src/main.tsx` ilovani `src/App.tsx` orqali ishga tushiradi. `App.tsx` quyidagi qatlamlarni birlashtiradi:

- til konteksti;
- admin autentifikatsiya konteksti;
- foydalanuvchi autentifikatsiya konteksti;
- TanStack Query;
- React Router;
- umumiy toast va tooltip provayderlari.

Sahifalar lazy import orqali yuklanadi, shu sabab admin paneli va Three.js talab qiladigan daraxt o‘yini dastlabki bundle’ga to‘liq yuklanmaydi.

## Asosiy funksiyalar

- O‘zbek, rus va ingliz tillari.
- Til tanlovi brauzerda `ecokids:language` kaliti bilan saqlanadi.
- 7 ta o‘yin:
  - chiqindilarni saralash;
  - daraxt ekish;
  - ekologik viktorina;
  - qushni qutqarish;
  - eko-pazl;
  - eko-labirint;
  - okean tozalash.
- 17 ta ta’limiy maqola.
- Maqolalar hayvonlar, o‘simliklar, tajribalar va maslahatlar toifalariga bo‘lingan.
- Ma’lumotlar uch tilda saqlanadi.
- Foydalanuvchi ro‘yxatdan o‘tish, kirish va chiqish imkoniyatlari.
- Admin/moderator rollari va admin panel.
- Kontentni Supabase orqali saqlash yoki localStorage fallback’i.
- O‘yin natijalarini qurilma bo‘yicha saqlash.

## Ma’lumot oqimi

Loyihada ma’lumotlarni saqlashning ikkita yo‘li mavjud:

1. **Supabase** — maqolalar, viktorina savollari, qayta ishlash buyumlari, obunachilar, progress va profillar uchun.
2. **localStorage** — til, sessiya, admin hisoblari, o‘yin progressi va kontent ustmalarini saqlash uchun.

`useOverlayData.ts` ma’lumotni avval Supabase’dan yuklaydi. Agar Supabase’dan ma’lumot bo‘lmasa yoki so‘rovda xatolik bo‘lsa, kodning boshlang‘ich (base) ma’lumotlari ishlatiladi.

## Supabase ma’lumotlari

`schema.sql` quyidagi jadvallarni yaratadi:

- `profiles` — admin/moderator rollari;
- `articles` — uch tilli maqolalar;
- `quiz_questions` — uch tilli viktorina savollari;
- `recycle_items` — chiqindi saralash o‘yini buyumlari;
- `subscribers` — newsletter obunachilari;
- `progress` — device-based o‘yin natijalari.

Schema row-level security (RLS) siyosatlari va `updated_at` triggerlarini ham o‘z ichiga oladi.

## Ishga tushirish

Loyiha katalogiga o‘ting:

```sh
cd little-eco-explorers
npm install
npm run dev
```

Ilova Vite konfiguratsiyasiga ko‘ra `http://localhost:8080` manzilida ishga tushadi.

Build va lint:

```sh
npm run lint
npm run build
npm run preview
```

Supabase’dan foydalanish uchun quyidagi environment variable’lar kerak:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

`schema.sql` fayli Supabase SQL Editor’da bajarilishi kerak.

## 3D daraxt o‘yini

`TreeGamePage.tsx` Three.js renderer, sahna va kamera yaratadi. Daraxtlarni `public/models/` ichidagi GLTF va bin assetlardan yuklaydi:

- `apple_tree`;
- `pine_tree`;
- `palm`;
- `golden_tree`.

Sahna GPU resurslari uchun geometriya, material va texture’larni tozalaydi. Modellarning yuklanishi yoki yuklash xatosi uchun UI holatlar mavjud.

## Muhim nomuvofiqliklar

1. Ildiz `README.md`dagi matn loyiha haqidagi to‘liq README emas.
2. Qo‘llanma README’da 3 ta o‘yin va 16 ta maqola aytilgan, kodda esa 7 ta o‘yin va 17 ta maqola mavjud.
3. README’da backend yo‘qligi aytilgan, biroq loyiha Supabase client, schema, autentifikatsiya va server tomonida ma’lumot jadvallarini ishlatadi.
4. Admin standart loginlari frontend kodida ochiq saqlangan:
   - `admin / admin123`;
   - `moderator / mod123`.
5. Mahalliy foydalanuvchi fallback parollari `UserAuthContext.tsx` ichida `passwordHash` maydonida oddiy matn sifatida saqlanadi; bu haqiqiy parol hash’lash emas.
6. `schema.sql`dagi progress jadvallari uchun ayrim RLS siyosatlarida `true` sharti bor. Qurilmadagi aniq progress yozuvini boshqa device’lar o‘qirmasligi uchun siyosatlarni kuchaytirish kerak.
7. Admin profillarini Supabase’da yaratish va lokal staff ro‘yxatini sinxronlashtirish alohida fallback mexanizmlardan foydalanadi; autentifikatsiya oqimi to‘liq yagona va serverga bog‘liq emas.

## Xavfsizlik tavsiyalari

- Barcha admin va user amallarini Supabase Auth bilan to‘liq autentifikatsiya qilish.
- Default admin/moderator hisoblarini o‘chirish yoki birinchi ishga tushirishda majburiy almashtirish.
- Local user fallback parolini oddiy matn sifatida saqlashni to‘xtatish.
- `progress` jadvali RLS siyosatini device_id bilan cheklash.
- Admin va moderatorlar uchun server tomonda aniq rol tekshiruvi qo‘llash.
- Supabase’dagi kontentlarni public anon kalit bilan yozish siyosatlarini tekshirish.
- `.env` faylidagi konfiguratsiyalarni deploy secretlari orqali boshqarish.
- Repozitoriydan zaif yoki default hisob ma’lumotlarini o‘chirib, environment va secret boshqaruviga o‘tish.

## To‘liq ishlashi uchun tekshirishlar

- `schema.sql` Supabase loyihasida bajarilganini tekshirish.
- Supabase URL va anon key `.env`ga to‘g‘ri yozilganini tekshirish.
- Supabase Auth email provider sozlanganini tekshirish.
- RLS siyosatlarida public read va staff write amallari kutilganidek ishlashini tekshirish.
- `public/models/*/scene.gltf` va bin/tekstura assetlari to‘liq mavjudligini tekshirish.
- Vercel rewrite qoidasi SPA sahifalari uchun ishlashini tekshirish.
- Production build oldidan TypeScript strict va ESLint parametrlarini tekshirish.
