# سياسة الخصوصية — وازن | Privacy Policy — Wazen

**تاريخ السريان / Effective Date:** 2026-12-13

**المطوّر / Developer:** Karim Magdy — Ibtikar Solutions  
**التواصل / Contact:** `karim.magdy111@gmail.com` | <https://t.me/ibtikar_wazen>

---

## العربية

### 1. الخلاصة
تطبيق **وازن** تطبيق محلي أولاً (Local-First) لإدارة السيولة الشخصية والأمانات والسلف. لا نجمع بياناتك المالية ولا نرسلها إلى خوادمنا أو نبيعها. تبقى قاعدة بياناتك على جهازك؛ وإذا فعّلت النسخ الاختياري، يرفع التطبيق أرشيفاً إلى حساب Google Drive الذي تختاره، وفق ما توضحه هذه السياسة.

### 2. البيانات التي يُنشئها المستخدم وأين تُحفظ
- قاعدة البيانات الأصلية، بما فيها الحسابات والدفاتر والقيود والسلف ونقاط المطابقة والتصنيفات والوسوم، تُحفظ **محلياً على جهازك** داخل SQLite (`wazen_books.sqlite`).
- لا يوجد حساب أو خادم خاص بوازن ولا مزامنة مستمرة. تسجيل الدخول إلى Google اختياري ويُستخدم فقط لمنح التطبيق إذناً بنسخ الأرشيف إلى Drive.
- تعطيل Android Auto Backup (`allowBackup="false"`) ومشاركة مجلد المستندات على iOS (`UIFileSharingEnabled=false`) يمنعان النسخ التلقائي لقاعدة البيانات. وهما منفصلان عن ميزة Drive الاختيارية التي يفعّلها المستخدم صراحةً.

### 3. النسخ الاحتياطي والتشفير
- يمكنك تصدير `wazen-books.json` ومشاركته يدوياً، أو اختيارياً ربط Google Drive وتفعيل النسخ التلقائي. عند تفعيله يرفع التطبيق أحدث أرشيف مرة يومياً عند أول فتح، كما يمكنك الرفع يدوياً واستعادة أحدث نسخة. النسخ التلقائي معطّل افتراضياً، ولا توجد مزامنة فورية بين الأجهزة.
- يُرفع الأرشيف إلى مجلد `Wazen Backups` في حساب Drive الذي تختاره، ويحتفظ التطبيق بأحدث ملف نسخة واحد. الإذن `drive.file` يقتصر على الملفات التي ينشئها التطبيق. قد يحتوي الأرشيف على البيانات المالية التي اخترت حفظها؛ لا يُرسل إلى خوادم وازن، لكن Google تستلمه وتخزنه وفق [سياسة خصوصية Google](https://policies.google.com/privacy).
- يمكنك تفعيل تشفير الأرشيف بكلمة مرور (`AES-256-GCM` + `PBKDF2-HMAC-SHA256`) قبل رفعه. تُحفظ كلمة المرور في التخزين الآمن المحلي ولا تُرسل إلى Google أو وازن. يجب إدخالها على الجهاز الجديد لاستعادة نسخة مشفّرة؛ لا يمكن استرجاعها إذا فُقدت. النسخة غير المشفّرة يمكن قراءتها لمن لديه صلاحية الوصول إلى ملفك في Drive.

### 4. الأمان وقفل التطبيق
- رمز الدخول (PIN) يُحفظ محلياً داخل مخزن الأمان بنظام التشغيل (`FlutterSecureStorage`) كقيمة مهشّمة ومملّحة (`PBKDF2-HMAC-SHA256`) ولا يغادر جهازك.
- المصادقة بالبصمة/الوجه تُدار بالكامل عبر نظام التشغيل، ولا يطّلع التطبيق على بياناتك الحيوية.

### 5. الاتصال بالإنترنت
- يستخدم التطبيق الإنترنت عند طلب **«تحديث الأسعار»** لجلب أسعار الصرف من (`api.frankfurter.app` و`open.er-api.com`)؛ ويُرسل حينها رموز العملات فقط دون مبالغ أو معرّفات شخصية.
- إذا ربطت Drive وفعّلت النسخ أو طلبت الرفع/الاستعادة يدوياً، يتصل التطبيق بخدمات Google للمصادقة وإدارة ملف النسخة. يُرسل محتوى الأرشيف إلى Drive مباشرةً؛ وعند تفعيل التشفير يُرسل محتوى مشفّراً. لا يمر هذا الاتصال عبر خادم لوازن.

### 6. التتبع والإعلانات وسجلات الأعطال
- لا يحتوي التطبيق على أي إعلانات أو حزم تحليلات أو تتبع سلوك أو تقارير أعطال تلقائية (لا Firebase Analytics ولا Crashlytics ولا Sentry).
- عند حدوث عطل تقني، يُحفظ سجل تشخيص تقني محلي (`wazen_diagnostics.log`) على جهازك **دون أي بيانات مالية أو أسماء حسابات أو ملاحظات**، ولا يُشارك معنا إلا إذا اخترت أنت تصديره وإرساله يدوياً عبر البريد أو تيليجرام.

### 7. حذف البيانات
- يمكنك مسح بياناتك المحلية من داخل التطبيق عبر **«الإعدادات ← حذف البيانات والبدء من جديد»**، أو عبر إلغاء تثبيت التطبيق. لا يؤدي ذلك إلى حذف نسخة Google Drive؛ كما أن إيقاف النسخ أو فصل الحساب لا يحذفها. احذف الملف من مجلد `Wazen Backups` في Google Drive إذا أردت إزالته نهائياً.

### 8. التعديلات والتواصل
- إذا تغيّرت هذه السياسة مستقبلاً، سنحدّث تاريخ السريان وننشر النسخة المحدّثة هنا وداخل التطبيق.
- لأي استفسار متعلق بالخصوصية تواصل عبر: `karim.magdy111@gmail.com`.

---

## English

### 1. Summary
**Wazen** is a local-first personal finance, custody, and loan ledger app. We do not collect your financial data, send it to Wazen-operated servers, or sell it. Your database stays on your device; if you enable the optional backup, the app uploads an archive to the Google Drive account you choose, as described below.

### 2. User Data & Local Storage
- The primary database, including accounts, ledgers, entries, loans, checkpoints, categories, and tags, is stored **locally on your device** in SQLite (`wazen_books.sqlite`).
- Wazen has no Wazen-operated account or server and does not continuously sync data. Optional Google sign-in is used only to authorize backups to Drive.
- Android automatic backup (`allowBackup="false"`) and iOS document file sharing (`UIFileSharingEnabled=false`) are disabled to prevent automatic copying of the database. They are separate from the optional, explicitly enabled Drive backup.

### 3. Backups & Encryption
- You can manually export and share `wazen-books.json`, or optionally connect Google Drive and enable backups. When enabled, the app uploads the latest archive once per local calendar day on the first app opening; you can also upload manually or restore the latest backup. Automatic backups are off by default, and this is not real-time device sync.
- The archive is stored in the `Wazen Backups` folder in the Drive account you choose; the app keeps one latest backup file. The `drive.file` permission is limited to files created by the app. The archive may contain the financial data you chose to back up. It is not sent to Wazen servers, but Google receives and stores it under [Google's Privacy Policy](https://policies.google.com/privacy).
- You may encrypt the archive with a password (`AES-256-GCM` + `PBKDF2-HMAC-SHA256`) before upload. The password is kept in local secure storage and is not sent to Google or Wazen. You must enter it again on a new device to restore an encrypted backup; it cannot be recovered if lost. An unencrypted archive can be read by anyone with access to that Drive file.

### 4. Security & App Lock
- Your optional app PIN is stored locally in OS secure storage (`FlutterSecureStorage`) as a salted `PBKDF2-HMAC-SHA256` hash and never leaves your device.
- Biometric unlock (fingerprint / Face ID) is handled exclusively by the operating system; Wazen never accesses raw biometric data.

### 5. Network Usage
- Internet access is used when you request **Refresh Rates** from `api.frankfurter.app` (with `open.er-api.com` as fallback); only currency codes are sent for that request.
- If you connect Drive and enable backups or request upload/restore, the app contacts Google services for authorization and backup-file operations. The archive is sent directly to Drive; when encryption is enabled, its contents are encrypted before upload. This traffic does not pass through a Wazen-operated server.

### 6. Analytics, Ads, and Diagnostics
- Wazen contains **zero** ads, **zero** analytics/tracking SDKs, and **zero** automatic crash reporting services.
- Technical error diagnostics are stored locally in `wazen_diagnostics.log` with **no financial data, balances, account names, or notes**, and are shared only if you manually export and send them to support.

### 7. Data Deletion
- You can erase local financial data from **Settings → Delete data and start over**, or by uninstalling the app. This does not delete a Google Drive backup; disabling backups or disconnecting the account does not delete it either. Delete the file from the `Wazen Backups` folder in Google Drive if you want it removed.

### 8. Updates & Contact
- Any future updates to this policy will be published with a revised effective date.
- Privacy inquiries: `karim.magdy111@gmail.com` or <https://t.me/ibtikar_wazen>.
