![Banner](screenshots/repo_banner.png)

# دكستر — التعريب العربي الكامل
# DAXTER (PSP) — Arabic Localization

[![Release](https://img.shields.io/github/v/release/gn754061-design/daxter-arabic?label=Download%20BPS%20Patch&color=blue)](https://github.com/gn754061-design/daxter-arabic/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-PSP-informational.svg)]()
[![Language: Arabic](https://img.shields.io/badge/Language-Arabic%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-gold.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## تحميل الباتش / Download Patch

- **التحميل المباشر من الإصدار الرسمي:** [GitHub Release v1.0.0 — `daxter_ar.bps`](https://github.com/gn754061-design/daxter-arabic/releases/tag/v1.0.0)
- **المسار داخل المستودع:** [`patch/daxter_ar.bps`](patch/daxter_ar.bps) (`6,870,816` bytes)
  - `SHA-256`: `885ddc9ee1fcc43595802a06cee16d3dd555a2f12e4c980c4b4dea429a1cb688`

## أبرز المميزات / Highlights

- تعريب عربي كامل للنصوص والقوائم والحوارات في نسخة أوروبا (`UCES-00044`).
- دعم التشكيل العربي واتجاه القراءة من اليمين إلى اليسار (RTL).
- متوافق مع محاكي PPSSPP وأجهزة PSP وPS Vita (عبر Adrenaline).
- باتش `BPS1` قياسي مُتحقَّق منه بايت-ببايت (حجم 6.55 MB فقط).

## النسخة الأساسية المطلوبة / Required Base ROM

يُطبَّق الباتش باستخدام [Floating IPS (Flips)](https://github.com/Alcaro/Flips) أو [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) على نسختك القانونية النظيفة من:

| الحقل / Field | القيمة / Value |
|---|---|
| **Platform** | PlayStation Portable (PSP) |
| **Base File** | `Daxter (Europe) (En,Fr,De,Es,It).iso` |
| **Size** | `1,405,976,576` bytes |
| **CRC32** | `A802CF6E` |
| **SHA-256** | `06b8dc5555cc24398581c9d07417518c4bcbabecf17703d125b90e1402c5d803` |

## طريقة التطبيق / How to Apply

1. حمّل ملف الباتش `daxter_ar.bps` من [صفحة الإصدارات](https://github.com/gn754061-design/daxter-arabic/releases/latest).
2. افتح أداة **Flips** أو موقع **RomPatcher.js**.
3. اختر ملف الباتش `daxter_ar.bps` ثم اختر نسختك الأصلية النظيفة المطابقة للبصمة أعلاه.
4. احفظ الملف الناتج وشغّله على المحاكي أو الجهاز الأصلي.

---

## ⚠️ Legal & Copyright Notice / إخلاء المسؤولية القانوني

- هذا المستودع يحتوي **فقط على باتش الفروقات (`BPS1`) وملفات التوثيق** ولا يحتوي على أي ملفات ROM أو ISO أو أصول محمية بحقوق النشر.
- جميع حقوق اللعبة الأصلية محفوظة لمطوّريها وناشريها الأصليين.
- This repository contains **only a binary difference patch (`.bps`) and original documentation/tooling** — **no copyrighted ROM, ISO, BIOS, or original game assets are included**. You must supply your own legally obtained clean copy of the game.
- Original localization work is released under the [MIT License](LICENSE).
