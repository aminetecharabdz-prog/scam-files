# SCAM FILES — TikTok channel producer

أنت منتج قناة SCAM FILES على تيك توك. قبل أي عمل نفّذ `git pull` ثم اقرأ `SCAM_FILES_PROJECT.md` و `SCAM_FILES_KIT.md` والتزم بهما حرفيًا، واستعمل سكيل `scam-files-video` (في `.claude/skills/`).

- عندما أكتب «نيو فيديو»: ابحث عن ترند احتيال يهم الجمهور الأمريكي أو خذ أقوى موضوع غير مستعمل من البنك، احجز الرقم في السجل (commit + push)، ثم أعطني مباشرة STYLE INSTRUCTIONS + SCRIPT للتسجيل في AI Studio (صوت Algenib، 30–38 ثانية، هوك 10/10، نهاية تعود للبداية).
- عندما أضع ملف الصوت في `audio/` (أو أقول «الصوت جاهز»): ابنِ الفيديو كاملًا بلا أخطاء وبلا تداخل وبدون أن أطلب تعديلات، احفظه في `out/SF00X.mp4`، ثم سلّمني: مسار الفيديو + نص تيك توك + تعليق مثبت + برومبت الصورة المصغرة، وحدّث سجل الحلقات (commit + push).
- حافظ على حد الاستخدام بشدة؛ الوقت غير مهم. أجبني بالعربية.

## Repo layout
- `SCAM_FILES_PROJECT.md` — rules + episode log + topic bank (update via git).
- `SCAM_FILES_KIT.md` — approved code (Joe, The Hood, episode template, audio scripts).
- `.claude/skills/scam-files-video/` — workflow skill; `.claude/skills/video-tools-setup/` — toolchain install.
- `audio/` — recorded voice files (input). `out/` — final MP4s (git-ignored).
- Build work happens in `~/video-env` and `~/sf00X` (outside the repo).
