# Avtojara — Premium Avtomobil Ijarasi Platformasi

Professional, zamonaviy va to‘liq ishlaydigan React loyihasi. Avtomobil ijarasi katalogi, yangi mashina qo‘shish, narx bo‘yicha saralash, dark/light mode va localStorage bilan ma’lumotlarni saqlash imkoniyatlari mavjud.

---

## Loyiha haqida

**Avtojara** — premium ko‘rinishdagi avtomobil ijarasi veb-ilovasi. Foydalanuvchi:

- Bosh sahifada avtomobillar katalogini ko‘radi
- Narx bo‘yicha (arzon → qimmat / qimmat → arzon) saralaydi
- `/add` sahifasi orqali yangi avtomobil qo‘shadi
- Dark / Light rejimini almashtiradi
- Qo‘shilgan ma’lumotlar localStorage da saqlanadi (sahifa yangilanganda yo‘qolmaydi)

Dizayn: premium dark/light tema, hover animatsiyalar, responsive (telefon, planshet, desktop).

---

## Ishlatilgan texnologiyalar

| Texnologiya       | Maqsad                          |
|-------------------|---------------------------------|
| React 18          | UI kutubxonasi                  |
| Vite 5            | Build tool va dev server        |
| JavaScript (ES6+) | Asosiy til                      |
| React Router DOM  | Sahifalar orasida navigatsiya   |
| Context API       | Global state (cars + theme)     |
| CSS3              | Stil va animatsiyalar           |
| localStorage      | Ma’lumotlarni doimiy saqlash    |

---

## Loyihani ishga tushirish

### Talablar
- Node.js 18+ 
- npm

### Qadamlar

```bash
# 1. ZIP ni oching yoki repodan klonlang
cd avtojara-app

# 2. Bog‘liqliklarni o‘rnating
npm install

# 3. Development serverni ishga tushiring
npm run dev
```

Brauzerda `http://localhost:5173` ochiladi.

### Production build

```bash
npm run build
npm run preview
```

`dist/` papkasida tayyor statik fayllar hosil bo‘ladi.

---

## GitHub'ga yuklash

```bash
# Loyiha papkasiga kiring
cd avtojara-app

# Git init (agar yangi bo‘lsa)
git init

# Barcha fayllarni qo‘shing
git add .

# Commit
git commit -m "Initial commit: Avtojara - Premium car rental platform"

# GitHub'da yangi repo yarating, keyin:
git remote add origin https://github.com/YOUR_USERNAME/avtojara.git
git branch -M main
git push -u origin main
```

> `.gitignore` allaqachon `node_modules` va `dist` ni e’tiborsiz qoldiradi.

---

## Vercel'ga deploy qilish

1. [vercel.com](https://vercel.com) ga kiring va GitHub bilan ulang.
2. **Add New Project** → GitHub reponi tanlang.
3. Framework Preset: **Vite** (avtomatik aniqlanadi).
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. **Deploy** tugmasini bosing.

`vercel.json` faylida SPA routing sozlangan:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

Bu `/add` kabi client-side route’lar ishlashini ta’minlaydi.

**Muhim:** API key yoki environment variable talab qilinmaydi.

---

## Loyiha tuzilishi

```
avtojara-app/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   └── CarCard.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── AddCar.jsx
│   ├── context/
│   │   └── CarsContext.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
├── vercel.json
├── .gitignore
└── README.md
```

---

## Asosiy funksiyalar

### 1. Katalog
- 6 ta boshlang‘ich avtomobil (Mercedes, BMW, Tesla, Audi, Toyota, Porsche)
- Har bir kartochkada: rasm, nom, yil, kunlik narx, qisqa tavsif
- Hover effektlari va animatsiyalar

### 2. Yangi mashina qo‘shish (`/add`)
- Forma: nom, kunlik narx, yil
- Validatsiya: bo‘sh maydonlar, musbat narx, yil oralig‘i (1990 – hozirgi yil)
- Xatolik xabarlari va success notification
- Context orqali umumiy `cars` state’ga qo‘shiladi
- `navigate('/')` bilan bosh sahifaga qaytadi

### 3. Saralash
- Arzon → Qimmat
- Qimmat → Arzon
- Asl massiv o‘zgarmaydi (`[...cars].sort(...)`)

### 4. Dark / Light mode
- Navbar’dagi tugma orqali almashtirish
- Tanlov localStorage’da saqlanadi

### 5. Persistence
- `cars` va `theme` localStorage’da saqlanadi
- Sahifa yangilanganda ma’lumotlar yo‘qolmaydi

---

## PROMPT (Nima + Qanday + Qayerda)

Quyida ushbu loyihani yaratish uchun ishlatilgan asosiy talablar va amalga oshirilgan yechimlar:

**Nima yaratildi:**
- Professional avtomobil ijarasi platformasi “Avtojara”
- Premium dark/light dizayn, responsive, animatsiyali UI
- Katalog (6+ mashina), `/add` forma, narx bo‘yicha saralash
- Navbar (logo, linklar, theme toggle)
- localStorage orqali ma’lumotlarni saqlash
- GitHub + Vercel tayyor konfiguratsiya

**Qanday texnologiyalar va logikalar:**
- React + Vite + JavaScript
- React Router DOM (BrowserRouter, Routes, Route, NavLink, useNavigate)
- Context API (`CarsContext`) — `cars` va `theme` umumiy state
- `useState` + `useEffect` + `useMemo` (saralash)
- Form validatsiya (bo‘sh maydon, narx > 0, yil oralig‘i)
- localStorage read/write
- CSS custom properties (CSS variables) orqali tema
- `vercel.json` rewrites SPA uchun

**Qaysi fayllarda bajarilgan:**
| Fayl | Vazifa |
|------|--------|
| `src/context/CarsContext.jsx` | Global state, addCar, theme, localStorage |
| `src/pages/Home.jsx` | Hero, katalog, saralash |
| `src/pages/AddCar.jsx` | Forma, validatsiya, navigate |
| `src/components/Navbar.jsx` | Navigatsiya, theme toggle, mobile menu |
| `src/components/CarCard.jsx` | Avtomobil kartochkasi |
| `src/App.jsx` | Router va layout |
| `src/App.css` + `src/index.css` | Barcha stillar va temalar |
| `vercel.json` | Client-side routing |

---

## Muallif

React practice loyihasi sifatida yaratilgan.  
Barcha kodlar to‘liq, TODO yoki bo‘sh komponent yo‘q.
