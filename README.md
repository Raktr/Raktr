# إعداد Raktr (مرة وحدة فقط)

المزامنة والدردشة تستخدمان Firebase المجاني. أنت تعمل الإعداد مرة وحدة، والمستخدمون يضغطون "دخول بـ Google" بس.

1. افتح console.firebase.google.com وأنشئ مشروع.
2. Authentication ← Sign-in method ← فعّل Google.
3. Firestore Database ← Create database ← Rules، والصق:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{u} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == u;
      match /items/{i} { allow read, write: if request.auth.uid == u; }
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

4. Project settings ← Your apps ← Web (</>) ← انسخ firebaseConfig، والصق apiKey وauthDomain وprojectId وappId داخل `CFG` في آخر index.html.
5. ارفع الملفات على استضافة https (Firebase Hosting أو GitHub Pages أو Netlify).
6. Authentication ← Settings ← Authorized domains: أضف دومين موقعك.

## الذكاء الاصطناعي
- بدون مفتاح: النص يشتغل عبر خدمة مجانية (pollinations)، وقد تكون مشغولة أحياناً.
- الصور وتحليل الأكل بالصورة: تحتاج مفتاح Gemini مجاني (الإعدادات ⚙️).
