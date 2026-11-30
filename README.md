<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1c1a17,55:3a2c20,100:c08a5b&height=200&section=header&text=MIDAD&fontSize=64&fontColor=f4ece0&fontAlignY=38&desc=An%20Arabic%20quotes%20and%20poetry%20library&descSize=18&descAlignY=60&animation=fadeIn" width="100%" alt="MIDAD, an Arabic quotes and poetry library" />

**A calm space where readers share the words that stayed with them.**

<a href="https://i4zln.github.io/midad-farewell/"><img src="https://img.shields.io/badge/Farewell_Page-Visit-c08a5b?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Farewell page" /></a>

<img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12" />
<img src="https://img.shields.io/badge/PHP_8.3-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.3" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Tests-Pest-0b7a4b?style=flat-square" alt="Pest tests" />

<br /><br />

<a href="https://i4zln.github.io/midad-farewell/"><img src="https://raw.githubusercontent.com/I4zln/midad-farewell/3e86cf2e32c49bff1f789db892d390a67dfde983/screenshot.png" width="460" alt="MIDAD farewell page" /></a>

[English](#english) · [العربية](#arabic)

</div>

<a id="english"></a>

## About

MIDAD (مِداد, "ink") is a calm Arabic space for quotes and poetry. Anyone can read and search the library; members share the quotes that stayed with them, save what they love, comment, and follow readers with similar taste. The whole interface is Arabic and right-to-left, with light and dark themes, and works on phones and desktops.

It is my individual final project for the Masar Al-Qimma camp at Tuwaiq Club (programming and development track), built end to end, from the database to the interface and deployment.

## Farewell page

MIDAD has completed its run and the live site is now closed. A [farewell page](https://i4zln.github.io/midad-farewell/) stays online with a thank-you note to everyone who wrote and read, the platform's numbers, and the members' leaderboard.

## Demo

https://github.com/user-attachments/assets/3f2f7deb-1b3d-498b-b8ab-2a2ee39a2ced

## Features

- **Library:** browse, search by text, author or source, and filter by category
- **Discover:** one quote per screen, or a timeline of cards, ranked for each reader by freshness, appreciation and their favourite categories and authors ([how it ranks](docs/FEED_ALGORITHM.md))
- **Community:** likes, saves, comments, follows and notifications
- **Profiles:** bio, links, profile picture and cover (animated GIFs welcome)
- **Literary pages:** the seven Mu'allaqat and a guide to the poets
- **Sharing:** copy a quote, share its link, or share it as a generated image
- **Admin panel:** site numbers, search and moderate every quote, and a safe password-recovery flow that works even when email cannot be sent

## Screenshots

<table>
<tr>
<td width="77%"><img src="docs/screenshots/discover.png" width="100%" alt="Discover, one quote per screen" /></td>
<td width="23%"><img src="docs/screenshots/mobile-discover.png" width="100%" alt="Discover on a phone" /></td>
</tr>
<tr>
<td width="77%"><img src="docs/screenshots/quotes-light.png" width="100%" alt="The library in the light theme" /></td>
<td width="23%"><img src="docs/screenshots/mobile-home-light.png" width="100%" alt="Home page on a phone" /></td>
</tr>
</table>

## Built with care

- **Security:** hashed passwords, CSRF protection, a strict Content-Security-Policy, HTTPS-only cookies, rate limits on sign-in and on members' actions, and real-content checks on every upload
- **Performance:** a fixed number of queries per page, indexes for every list, and a load test with 50 visitors at once where 95% of requests finished in under 150 ms with zero errors ([load test](load-test/README.md))
- **Tests:** 140+ automated feature tests with Pest
- **Accessibility:** keyboard navigation, visible focus and respect for reduced motion

## Tech stack

Laravel 12 · PHP 8.3 · Blade · Vite · PostgreSQL (SQLite for local development) · Docker · Render

## Run it locally

You need PHP 8.2+ with the SQLite extension, Composer, and Node.js 18+.

```sh
composer install
cp .env.example .env            # PowerShell: copy .env.example .env
php artisan key:generate
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
php artisan migrate --seed
npm install && npm run build
php artisan serve
```

Open `http://127.0.0.1:8000` and create an account. The database starts empty.

Run the tests (they use an in-memory database and never touch yours):

```sh
php artisan test
```

## Documentation

| File | What it covers |
|:--|:--|
| [docs/SRS.md](docs/SRS.md) | Software requirements specification |
| [docs/ERD.mmd](docs/ERD.mmd) | Database diagram (Mermaid) |
| [docs/FEED_ALGORITHM.md](docs/FEED_ALGORITHM.md) | How Discover orders quotes |
| [DEPLOY.md](DEPLOY.md) | Deploying with Docker on Render |
| [load-test/README.md](load-test/README.md) | Running the k6 load test |

## Author

**Abdulaziz Al-Matrafi**, Software Engineering student at Umm Al-Qura University.
[LinkedIn](https://www.linkedin.com/in/abdulaziz-al-matrafi/) · [GitHub](https://github.com/I4zln)

---

<a id="arabic"></a>

<div dir="rtl">

## عن مِداد

مِداد مساحة عربية هادئة للاقتباسات والشعر. يقرأ فيها الجميع ويبحثون في المكتبة، ويشارك الأعضاء الاقتباسات التي تركت فيهم أثرًا، ويحفظون ما يعجبهم، ويعلّقون، ويتابعون من يشبههم ذوقًا. الواجهة عربية بالكامل من اليمين إلى اليسار، بوضعين فاتح وداكن، وتعمل على الجوال والحاسب.

وهو مشروعي النهائي الفردي في معسكر مسار القمة بنادي طويق (مسار البرمجة والتطوير)، بنيته كاملًا من قاعدة البيانات إلى الواجهة والنشر.

**صفحة الختام:** أدت المنصة مهمتها وأُغلق الموقع، وبقيت [صفحة الختام](https://i4zln.github.io/midad-farewell/) شاهدة عليها، فيها كلمة شكر وأرقام المنصة ولوحة الشرف.

## المزايا

- **المكتبة:** تصفّح الاقتباسات وابحث بالنص أو الكاتب أو المصدر، وصنّفها
- **«اكتشف»:** اقتباس واحد في كل شاشة أو قائمة متصلة، مرتّبة لكل قارئ حسب حداثتها وتفاعل القرّاء معها وتصنيفاته وكتّابه المفضّلين
- **المجتمع:** الإعجاب والحفظ والتعليق والمتابعة والإشعارات
- **الملف الشخصي:** نبذة وروابط وصورة شخصية وغلاف، ويمكن أن تكون GIF متحركة
- **صفحات أدبية:** المعلّقات السبع ودليل للشعراء
- **المشاركة:** نسخ الاقتباس أو مشاركة رابطه أو مشاركته صورةً
- **لوحة الإدارة:** أرقام الموقع، والبحث في كل الاقتباسات وحذف ما لا يناسب، واستعادة آمنة لكلمة المرور حتى حين يتعذّر إرسال البريد

## الجودة

- **الحماية:** كلمات مرور مشفّرة، وحماية من CSRF، وسياسة أمان صارمة للمحتوى، وحدود للطلبات، وفحص حقيقي لكل صورة تُرفع
- **الأداء:** عدد ثابت من الاستعلامات لكل صفحة، وفهارس لكل قائمة، واختبار ضغط بخمسين زائرًا في الوقت نفسه: 95% من الطلبات أقل من 150 جزءًا من الثانية دون أي خطأ
- **الاختبارات:** أكثر من 140 اختبارًا آليًا

## التشغيل محليًا

تحتاج PHP 8.2 أو أحدث مع امتداد SQLite، وComposer، وNode.js 18 أو أحدث، ثم شغّل الأوامر المذكورة في قسم [Run it locally](#run-it-locally) بالترتيب، وافتح `http://127.0.0.1:8000` وأنشئ حسابًا.

## صاحب المشروع

**عبدالعزيز المطرفي**، طالب هندسة البرمجيات في جامعة أم القرى.

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c08a5b,45:3a2c20,100:1c1a17&height=100&section=footer" width="100%" alt="" />

</div>
