# نشر Boxy Order Builder — مجاناً مع مشاركة مباشرة بين الموظفين

النظام يعمل بوضعين:

- **الوضع المحلي (الحالي):** بدون إعداد — الطلبات تُحفظ في متصفح كل جهاز فقط.
- **الوضع السحابي:** بعد لصق إعدادات Firebase — قائمة واحدة مشتركة، أي إضافة أو تعديل
  يظهر عند الجميع فوراً، مع تسجيل دخول مشترك يحمي بيانات الزبائن.

كل الخدمات أدناه مجانية ولا تحتاج بطاقة ائتمان.

---

## الخطوة 1: إنشاء مشروع Firebase (مرة واحدة)

1. افتح <https://console.firebase.google.com> وسجّل بحساب Google.
2. اضغط **Add project** → اكتب اسماً (مثل `boxy-orders`) → عطّل Google Analytics → **Create project**.

## الخطوة 2: تفعيل قاعدة البيانات

1. من القائمة الجانبية: **Build → Realtime Database → Create Database**.
2. اختر الموقع (مثلاً `europe-west1`) → اختر **Locked mode** → **Enable**.
3. افتح تبويب **Rules** واستبدل المحتوى بهذا ثم **Publish**:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

(المعنى: لا يقرأ أو يكتب أحد إلا بعد تسجيل الدخول.)

4. انسخ **رابط قاعدة البيانات** الظاهر أعلى صفحة Data — يشبه:
   `https://boxy-orders-default-rtdb.europe-west1.firebasedatabase.app`

## الخطوة 3: إنشاء حساب الدخول المشترك

1. **Build → Authentication → Get started**.
2. في تبويب **Sign-in method** فعّل **Email/Password**.
3. في تبويب **Users** اضغط **Add user** — أدخل بريداً وكلمة مرور
   (مثل `team@boxy-orders.com` — لا يشترط أن يكون بريداً حقيقياً موجوداً).
4. شارك البريد وكلمة المرور مع الموظفين الثلاثة.

## الخطوة 4: نسخ الإعدادات إلى الملف

1. اضغط ⚙ (Project settings) → قسم **Your apps** → أيقونة الويب `</>`.
2. سجّل التطبيق باسم أي شيء (بدون Hosting) → ستظهر قيم `firebaseConfig`.
3. افتح `index.html` وابحث عن `FIREBASE_CONFIG` والصق القيم الأربع:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza....",                                        // من firebaseConfig
  authDomain: "boxy-orders.firebaseapp.com",                 // من firebaseConfig
  databaseURL: "https://boxy-orders-default-rtdb....app",    // رابط الخطوة 2.4
  projectId: "boxy-orders"                                   // من firebaseConfig
};
```

ملاحظة: `databaseURL` أحياناً لا يظهر في `firebaseConfig` — خذه من صفحة Realtime Database نفسها.

## الخطوة 5: رفع الموقع (استضافة مجانية)

أسهل طريقة — **Netlify**:

1. سجّل مجاناً في <https://app.netlify.com>.
2. افتح <https://app.netlify.com/drop> واسحب ملف `index.html` (أو المجلد كاملاً) إلى الصفحة.
3. ستحصل على رابط مثل `https://something.netlify.app` — يمكن تغيير الاسم من
   **Site settings → Change site name**.
4. شارك الرابط مع الموظفين.

لتحديث الموقع لاحقاً: افتح صفحة الموقع في Netlify → تبويب **Deploys** → اسحب الملف المعدّل.

## الخطوة 6: نقل الطلبات الحالية (اختياري)

1. على الجهاز القديم (النسخة المحلية): اضغط **💾 نسخة احتياطية** — ينزل ملف JSON.
2. على الموقع الجديد بعد تسجيل الدخول: اضغط **استيراد** واختر الملف.

---

## حدود الخطة المجانية (أكثر من كافية لثلاثة موظفين)

| الخدمة | الحد المجاني | استهلاكك التقريبي |
|---|---|---|
| Firebase Realtime DB | تخزين 1 GB، تنزيل 10 GB/شهر | بضعة ميغابايت |
| Firebase Auth | 50,000 مستخدم نشط/شهر | 3 |
| Netlify | 100 GB نقل/شهر | لا يُذكر |

## ملاحظات أمان

- لا تشارك رابط الموقع أو كلمة المرور خارج الفريق.
- قيم `FIREBASE_CONFIG` ليست سرية — الحماية الحقيقية هي قواعد قاعدة البيانات (الخطوة 2.3)
  التي تمنع أي وصول بدون تسجيل دخول.
- لتغيير كلمة المرور: Firebase Console → Authentication → Users → ⋮ → Reset password.
