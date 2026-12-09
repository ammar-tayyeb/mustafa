<div dir="rtl">

# ALWAJI — نظام إدارة العلوة

تطبيق سطح مكتب لإدارة مكتب بيع الفواكه والخضر بالجملة: المبيعات، الديون، قوائم السواق، السحوبات والتقارير. يعمل **بدون إنترنت** وتُحفظ البيانات محلياً في SQLite.

> **English:** ALWAJI is an offline-first, Arabic (RTL) desktop app for a wholesale produce market office, built with Tauri 2, React 19 and SQLite.

![شاشة المبيعات](docs/screenshots/sales.png)

## المميزات

| القسم | الوظيفة |
|---|---|
| المبيعات | قوائم بيع مع الوزن والسعر والعمولة والحمالية، ثم ترحيلها |
| البگاگيل | إدارة حسابات الزبائن |
| الديون | متابعة الأرصدة، التسديد، وطباعة القوائم |
| السواق | فتح قائمة السائق، متابعة المواد، إغلاقها وطباعة الكشف |
| السحوبات | تسجيل السحوبات من الأرباح |
| سجل المعاملات | تاريخ العمليات المالية |
| التقارير | الدخل والعمولة والحمالية وصافي الأرباح حسب الفترة |
| الإعدادات | اسم العلوة، القيم الافتراضية، المواد، والنسخ الاحتياطي |

## لقطات الشاشة

البيانات الظاهرة تجريبية.

| السواق | الديون |
|---|---|
| ![السواق](docs/screenshots/drivers.png) | ![الديون](docs/screenshots/debts.png) |

| التقارير | الإعدادات |
|---|---|
| ![التقارير](docs/screenshots/reports.png) | ![الإعدادات](docs/screenshots/settings.png) |

## التقنيات

- **Tauri 2**: تطبيق سطح مكتب
- **React 19 + Vite 8**: الواجهة
- **Tailwind CSS 4 + shadcn/ui**: التصميم
- **SQLite** عبر `tauri-plugin-sql`: التخزين
- **React Router** للتنقل و **Vitest** للاختبارات

## البنية

```mermaid
flowchart LR
    UI["React pages"] --> DB["src/lib/db.js"]
    DB -->|"Tauri"| SQL[("SQLite: warehouse.db")]
    DB -->|"Browser"| LS[("localStorage")]
```

## دورة العمل

```mermaid
flowchart TD
    A["فتح قائمة السائق وإدخال المواد"] --> B["البيع للبگال"]
    B --> C["ترحيل القائمة"]
    C --> D{"يوجد باقٍ؟"}
    D -->|"نعم"| E["يضاف إلى دين البگال"]
    D -->|"لا"| F["سجل المعاملات والتقارير"]
    E --> F
```

## التشغيل

### المتطلبات

- Node.js **22.22** أو أحدث
- Rust وأدوات [متطلبات Tauri](https://tauri.app/start/prerequisites/) (للتشغيل كتطبيق سطح مكتب)

على Kali / Debian:

</div>

```bash
sudo apt update
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file \
  libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

<div dir="rtl">

### التثبيت

</div>

```bash
git clone https://github.com/ammar-tayyeb/ALWAJI.git
cd ALWAJI
npm install
```

<div dir="rtl">

### الأوامر

| الأمر | الوظيفة |
|---|---|
| `npm run dev` | معاينة في المتصفح على `http://localhost:3000` |
| `npm run tauri dev` | تشغيل تطبيق سطح المكتب |
| `npm run tauri build` | بناء مثبّت Windows ‏(MSI / NSIS)، يُنفّذ على Windows |
| `npm test` | تشغيل اختبارات الحسابات المالية |
| `npm run lint` | فحص الكود |

> **ملاحظة:** يجب أن تكون قيمة `build.devUrl` في `src-tauri/tauri.conf.json` هي `http://localhost:3000` حتى يعمل `npm run tauri dev`.

> **وضع المتصفح** للمعاينة فقط: بياناته في `localStorage` ومنفصلة عن بيانات التطبيق.

## هيكل المشروع

</div>

```text
├── migrations/        # مخطط قاعدة البيانات
├── src/
│   ├── pages/         # شاشات التطبيق
│   ├── components/    # مكونات مشتركة
│   ├── context/       # حالة البيانات
│   └── lib/           # قاعدة البيانات والحسابات المالية
└── src-tauri/         # إعدادات Tauri وكود Rust
```

<div dir="rtl">

## النسخ الاحتياطي

من **الإعدادات** اختر تصدير نسخة SQLite ‏(`.db`)، واحفظها بشكل دوري خارج الجهاز.

</div>
