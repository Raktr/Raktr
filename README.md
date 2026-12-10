# تشغيل Raktr (مجاني، مرة وحدة، حوالي 10 دقايق)

## أ) انشر التطبيق (يعطيك رابط)
1. افتح app.netlify.com/drop
2. اسحب ملف الـzip هذا (أو المجلد بعد فكه) داخل الصفحة. بعد ثواني يطلع لك رابط ينتهي بـ netlify.app
3. سجّل حساب مجاني في Netlify واضغط "claim" على الموقع، وإلا يُحذف خلال ساعة.
4. هذا رابط تطبيقك. أرسله لأصدقائك.

## ب) فعّل المزامنة والدردشة (Firebase، مجاني)
1. افتح console.firebase.google.com بحساب Google ← Create a project (أي اسم، وأطفئ Analytics).
2. القائمة اليسار: Build ← Authentication ← Get started ← Google ← Enable ← اختر إيميلك ← Save.
3. Build ← Firestore Database ← Create database ← اختر أي موقع ← Start in production mode ← Create.
4. تبويب Rules ← امسح كل شي والصق هذا ← Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{u} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == u;
      match /items/{i} { allow read, write: if request.auth.uid == u; }
    }
    match /usernames/{n} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }
    match /chats/{c} {
      allow read, update: if request.auth.uid in resource.data.m;
      allow create: if request.auth.uid in request.resource.data.m;
      match /messages/{x} {
        allow read, create: if request.auth.uid in get(/databases/$(db)/documents/chats/$(c)).data.m;
      }
    }
  }
}
```

5. الترس ⚙️ ← Project settings ← تحت "Your apps" اضغط أيقونة الويب `</>` ← اكتب أي اسم ← Register app ← انسخ الكتلة اللي تبدأ بـ const firebaseConfig = { ... }
6. Authentication ← Settings ← Authorized domains ← Add domain ← الصق دومين موقعك (مثل اسمك.netlify.app بدون https://).

## ج) اربط التطبيق
افتح رابط تطبيقك ← ⚙️ ← الصق الكتلة في خانة "إعدادات Firebase" ← حفظ ← بعدها اضغط "دخول Google / مزامنة" وسجّل دخول.
كل صديق يفتح نفس الرابط ويسجل دخول بحساب Google ويختار يوزره، وما يحتاج أي إعداد.

## الذكاء الاصطناعي
- النص يشتغل بدون مفتاح (خدمة مجانية قد تكون مشغولة أحياناً).
- الصور وتحليل الأكل بالصورة تحتاج مفتاح Gemini مجاني من aistudio.google.com/apikey، تلصقه في ⚙️ مرة وحدة.
