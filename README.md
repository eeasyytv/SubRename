# SubRename — مطابقة أسماء الترجمة / Subtitle Name Matcher

بيقرا الفولدر (وفولدراته الفرعية لو اخترت)، ويطابق الموسم والحلقة بين ملفات الفيديو وملفات الترجمة (S01E02 و 1x01 و "الحلقة ٠٥" وغيرها)، ويغيّر اسم الترجمة بس لاسم الفيديو. ملفات الفيديو عمرها ما بتتلمس. قبل التنفيذ بيعرض قايمتين (القديم والجديد) وبيطلب تأكيد، وفيه ملف لوج وزر تراجع. اللي مش مفهوم أو متكرر بيتخطى.

SubRename reads a folder (and optionally its subfolders), matches season and episode between video files and subtitle files (S01E02, 1x01, Arabic episode labels and others), and renames only the subtitle files to match the video names. Video files are never touched. Before it runs it shows the old and new names in two lists and asks for confirmation. It writes a log and has an undo button. Anything unclear or duplicated is skipped.

## التحميل / Download
من صفحة Releases نزّل `SubRename.zip`، فك الضغط وشغّل `SubRename.exe` (من غير تثبيت).

Grab `SubRename.zip` from the Releases page, unzip it, and run `SubRename.exe` (no install).

## الأمان / Security
- البرنامج **غير موقّع رقميا**، فممكن Windows SmartScreen أو برنامج الحماية يطلع تحذير غلط (false alarm). ده شائع في البرامج الصغيرة غير الموقّعة.
- **الكود المصدري لسه مش منشور هنا.** ده ملف جاهز بس، فمقدرش تبنيه بنفسك دلوقتي. لو مش واثق، متستخدمهوش. هيتضاف الكود لما يكون جاهز.
- بعد فك الضغط، قارن SHA-256 بتاع `SubRename.exe` بالقيمة دي:
  `a374b0ef085003503603f8c67076156514d843fc3c6153318f73cfb34ef8a26b`
- تقدر تبحث عن الـ SHA-256 ده بنفسك في بوابة Kaspersky Threat Intelligence: https://opentip.kaspersky.com/

- The exe is **unsigned**, so Windows SmartScreen or your antivirus may show a false alarm. This is common for small unsigned programs.
- **The source code is not published here yet.** This repository only holds the ready-made program, so you cannot build it yourself for now. If you are unsure, do not use it. The source will be added when it is available.
- After unzipping, compare the SHA-256 of `SubRename.exe` with:
  `a374b0ef085003503603f8c67076156514d843fc3c6153318f73cfb34ef8a26b`
- You can look up this SHA-256 yourself on the Kaspersky Threat Intelligence Portal: https://opentip.kaspersky.com/

It was tested on Windows by one person only; try it on a copy of your files first. / اتجرب على ويندوز من شخص واحد بس، جرّبه على نسخة من ملفاتك الأول.

`icon.ico` is the program icon.
