<div align="center">

**[🌐 English](README.md) · [🇮🇷 فارسی](README.fa.md)**

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-pimxcomp.pages.dev-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://pimxcomp.pages.dev)
[![Vercel](https://img.shields.io/badge/Vercel-pimxcomp.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://pimxcomp.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?style=flat-square&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D%20Scene-202330?style=flat-square&logo=threedotjs)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

# ⚛️ PIMXCOMP

**آزمایشگاه سه‌بعدی اعداد مختلط — 3D Complex Numbers Laboratory**

یک آزمایشگاه تعاملی و دوزبانه (**فارسی / انگلیسی**) برای بررسی و تجسم سه‌بعدی اعداد مختلط، ریشه‌های $n$-ام، توان‌ها و فرم قطبی/مثلثاتی به‌صورت لحظه‌ای؛ همراه با حل گام‌به‌گام، صفحه‌کلید ریاضی شناور، جدول مثلثاتی جزوه و صفحه آرگاند سه‌بعدی.

[🌐 مشاهده در Cloudflare Pages](https://pimxcomp.pages.dev) · [▲ مشاهده در Vercel](https://pimxcomp.vercel.app) · [💻 گیت‌هاب](https://github.com/MOHAMMADREZAABEDINPOOR/PIMX_COMP) · [🚀 پروفایل PIMX](https://github.com/MOHAMMADREZAABEDINPOOR)

## ✨ امکانات کلیدی

| قابلیت | توضیحات |
| :--- | :--- |
| 🧊 نمایشگر سه‌بعدی | صحنه تعاملی Three.js با چرخش، زوم، نمایش بردارها و چندضلعی ریشه‌ها |
| 🧮 حل گام‌به‌گام | تبدیل فرم دکارتی $a + bi$ به قطبی $(r, \theta)$ و استخراج تمام ریشه‌های $n$-ام |
| ⌨️ صفحه‌کلید ریاضی شناور | درج سریع رادیکال، کسر، $\pi$، $i$ و عملگرهای ریاضی |
| 📐 جدول مثلثاتی جزوه | دسترسی سریع به مقادیر مثلثاتی زوایای استاندارد |
| 🌐 دوزبانه | پشتیبانی کامل از فارسی (RTL) و انگلیسی (LTR) با تغییر آنی |
| 🌗 تم تیره و روشن | تم Matte Obsidian (تیره) و Swiss Paper (روشن) با انیمیشن دایره‌ای |
| 📱 کاملاً ریسپانسیو | طراحی بهینه از عرض `300px` در موبایل تا نمایشگرهای دسکتاپ |

## 🧭 نحوه استفاده

1. حالت محاسبه (ریشه‌گیری، توان یا عملیات مختلط) را انتخاب کنید.
2. مقادیر حقیقی و موهومی را وارد کنید یا با لمس فیلد، صفحه‌کلید ریاضی را باز کنید.
3. معادله زنده و مراحل حل گام‌به‌گام را مشاهده کنید.
4. در صحنه سه‌بعدی، دوربین را بچرخانید و روی هر ریشه کلیک کنید.

## 🚀 اجرای محلی

این پروژه بدون نیاز به مرحله Build اجرا می‌شود و تمام کد در `index.html` قرار دارد:

```bash
git clone https://github.com/MOHAMMADREZAABEDINPOOR/PIMX_COMP.git
cd PIMX_COMP
```

فایل `index.html` را مستقیماً در مرورگر باز کنید یا با یک سرور استاتیک اجرا کنید:

```bash
npx --yes serve .
```

## 🌍 دیپلوی

- **Cloudflare Pages:** `npx wrangler pages deploy . --project-name=pimxcomp` ← [pimxcomp.pages.dev](https://pimxcomp.pages.dev)
- **Vercel:** `npx vercel --prod` ← [pimxcomp.vercel.app](https://pimxcomp.vercel.app)

---

ساخته شده توسط **محمدرضا عابدین‌پور** · بخشی از اکوسیستم **PIMX**.
