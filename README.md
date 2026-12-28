# Dawati — demo invitation with a guest photo album

صفحة دعوة تجريبية (أسماء وهمية: عمر & مريم) فيها قسم **صور المعازيم** جوه تدفق الصفحة، والألبوم الخاص بالعروسين.

- صفحة الدعوة: `index.html`
- ألبوم العروسين: `album.html?t=VIEW_TOKEN` (بيفتح بمفتاح الألبوم بس)

## الخلفية (Supabase — مشروع `dawati-invites`)
منفصلة تمامًا عن مشروع زبونك: bucket خاص `dawati-albums` + جدولين `dawati_albums` و`dawati_album_media`.

- `dawati_albums`: `id`, `upload_token` (مفتاح الرفع اللي في صفحة الدعوة), `view_token` (مفتاح الألبوم للعروسين), `couple`, `event_date`, `allow_upload`
- `dawati_album_media`: صف لكل ملف مرفوع (`album_id`, `storage_path`, `mime`, `size_bytes`, `uploader`, `created_at`)
- RLS مفعّل على الجدولين بدون أي policy: anon مالوش وصول مباشر للجداول.
- كل العمليات عن طريق دوال `security definer`: `dawati_album_info`, `dawati_album_register`, `dawati_album_view`, `dawati_album_exists`.
- Storage policies:
  - insert مسموح لـ anon جوه فولدر `<upload_token>/` بس، وبس لو `allow_upload` مفتوح.
  - select مسموح بس لما الهيدر `x-album-key` يساوي `view_token` بتاع نفس الألبوم — يعني من غير المفتاح مفيش قراءة ولا قائمة ملفات.
- الصور بتتقدّم كروابط موقّعة (24 ساعة) بتتولد في صفحة الألبوم.

## إضافة القسم لصفحة دعوة موجودة
1. انسخ `<section class="section photos-section" id="photos">…</section>` + الـCSS بتاعه + بلوك `ALBUM` والـJS من `index.html`.
2. حط `uploadToken` بتاع العروسين.
3. ابعت للعروسين لينك الألبوم `album.html?t=<view_token>` (واتساب).
4. لتوليد ألبوم جديد: صف جديد في `dawati_albums` بـ`upload_token` و`view_token` عشوائيين (20 حرف).

## التهاني (wishes)
- خانة اسم اختياري + نص التهنئة + زرار إرسال في صفحة الدعوة (قسم «كلمة من قلبك تسعدهم» جوه التدفق).
- التهنئة بتتحفظ في `dawati_album_wishes` عن طريق `dawati_wish_add(upload_token, name, message)` — مفيش قراءة من غير مفتاح الألبوم.
- بتظهر للعروسين في `album.html` تحت الصور في قسم «التهاني» عن طريق `dawati_wish_list(view_token)`.
- بعد الحفظ بيظهر زرار «ابعت كمان على واتساب». لو حطيت رقم صاحب الدعوة في `HOST_WHATSAPP` (بصيغة دولية بدون +) الرسالة بتتوجه له على طول؛ لو سايبه فاضي بيفتح مشاركة واتساب عادية.
- الحدود: ٦٠٠ حرف للنص، ٦٠ للاسم، والجدول بيسمح بآخر ٣٠٠ تهنئة تتعرض.

## الحدود الحالية
- ١٠ ملفات في المرة، ٥٠ ميجا للملف، ضغط تلقائي للصور الأكبر من ١.٢ ميجا.
- الخطة المجانية: ١ جيجا تخزين لكل المشروع — فرح واحد كبير ممكن يعديها. الـPro بيدي ١٠٠ جيجا.
- مشروع Supabase المجاني بيتوقف مؤقتًا بعد أسبوع من عدم النشاط (بيترجع بتفعيل يدوي).
