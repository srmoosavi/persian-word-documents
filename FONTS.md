# Fonts

**This repository contains no font files.** Documents built with the skill only *name* fonts; the reader's computer supplies them. That keeps the repository free of licensing problems and lets every user choose.

## The four font paths

| Path | Body | Headings | Where the fonts come from | Redistribution |
|---|---|---|---|---|
| A — Classic Iranian official | B Nazanin, B Lotus, B Mitra, B Zar | B Titr, B Yekan | Installed with many Persian Windows setups and Persian Office add-ons | Terms are not clearly published. **Do not commit or attach these fonts**; let each user install them from their own source |
| B — Modern open-source | Vazirmatn, Sahel, Samim, Shabnam, Parastoo | Vazirmatn Bold, Estedad | Their official GitHub repositories (below) | Open font licenses (mostly SIL OFL 1.1) allow use and embedding; check each repository for its current license |
| C — System-safe | Tahoma, Arial, Segoe UI, Times New Roman | Bold weights of the same | Shipped with Windows and macOS | Licensed with the operating system; do not redistribute |
| D — Office-native | Calibri, Segoe UI | Segoe UI Semibold | Shipped with Microsoft Office / Windows | Licensed with Office/Windows; do not redistribute |

Official sources for path B:

- Vazirmatn — https://github.com/rastikerdar/vazirmatn
- Sahel — https://github.com/rastikerdar/sahel-font
- Samim — https://github.com/rastikerdar/samim-font (no longer developed)
- Shabnam — https://github.com/rastikerdar/shabnam-font (no longer developed)
- Parastoo — https://github.com/rastikerdar/parastoo-font
- Estedad — https://github.com/aminabedi68/Estedad
- Noto Naskh Arabic — https://fonts.google.com/noto/specimen/Noto+Naskh+Arabic
- Lalezar — https://fonts.google.com/specimen/Lalezar

## Recommended fonts and their use

| Font | نام فارسی | Use | کاربرد |
|---|---|---|---|
| B Nazanin | بی نازنین | Letters, contracts, office documents | مکاتبات، قراردادها و اسناد اداری |
| B Mitra | بی میترا | Minutes, letters, formal reports | صورت‌جلسه‌ها، نامه‌ها و گزارش‌های رسمی |
| B Lotus | بی لوتوس | Long reports, course notes | گزارش‌های طولانی، جزوه‌ها و مستندات |
| B Titr | بی تیتر | Main titles and headings only | فقط عنوان‌ها و سرفصل‌ها |
| Parastoo | پرستو | Educational and study texts | متون آموزشی و مطالعاتی |
| Sahel | ساحل | Reports and training material | گزارش‌ها و جزوه‌های آموزشی |
| Samim | صمیم | Guides, questionnaires | راهنماها و پرسشنامه‌ها |
| Vazirmatn | وزیرمتن | Technical reports, tables | گزارش‌های فنی و جدول‌ها |
| Estedad | استعداد | Proposals, modern documents | پروپوزال‌ها و مستندات مدرن |
| Shabnam | شبنم | Forms, checklists | فرم‌ها و چک‌لیست‌ها |
| IRANSans | ایران‌سنس | Catalogs, corporate documents (paid) | کاتالوگ‌ها و مستندات سازمانی (پولی) |
| Noto Naskh Arabic | نوتو نسخ | Books and long reading | کتاب و متن بلند |
| IRNazanin, IRMitra, IRLotus, IRTitr | فونت‌های استاندارد IR | Where standardized fonts are required | جایی که فونت استاندارد الزامی است |
| IranNastaliq | ایران نستعلیق | Decorative titles, «بسمه تعالی» | عنوان تزیینی و «بسمه تعالی» |
| Lalezar | لاله‌زار | Poster and catalog titles | عنوان پوستر و کاتالوگ |

The document-type matrix (which body and heading font for which document) is in section 3 of `SKILL.md`.

Licensing notes:

- **IRANSans / IRANSansX** is a commercial font; buy a license from FontIran (https://fontiran.com) before using it.
- **IR series and IranNastaliq** were released by Iran's Supreme Council of ICT / Supreme Council for Information Dissemination. Check the terms of the copy you download.

## Sharing documents outside your organization

If the reader may not have the fonts:

- choose path C, or
- embed the fonts in the file from Word: *File › Options › Save › Embed fonts in the file* (only for fonts whose license allows embedding), or
- also send a PDF.

## Preview fonts

`scripts/preview.sh` installs the npm package `vazirmatn` into a local `.preview-fonts/` folder and maps the document's font names to it **only for rendering previews** in LibreOffice. The `.docx` itself is not changed and still names the fonts you chose.
