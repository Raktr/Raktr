# تشغيل Raktr v7 (مجاني، مرة وحدة، حوالي 10 دقايق)

## أ) انشر التطبيق (يعطيك رابط)
1. افتح app.netlify.com/drop
2. اسحب ملف الـzip هذا (أو المجلد بعد فكه) داخل الصفحة. بعد ثواني يطلع لك رابط ينتهي بـ netlify.app
3. سجّل حساب مجاني في Netlify واضغط "claim" على الموقع، وإلا يُحذف خلال ساعة.
4. هذا رابط تطبيقك. أرسله لأصدقائك.

## ب) فعّل الحسابات والمزامنة والدردشة (Firebase، مجاني)
1. افتح console.firebase.google.com بحساب Google ← Create a project (أي اسم، وأطفئ Analytics).
2. Build ← Authentication ← Get started ← **Email/Password** ← Enable ← Save.
   (التطبيق يحوّل اليوزر إلى إيميل داخلي مثل `ahmed@raktr.app`، فالمستخدم يشوف يوزر وكلمة مرور فقط. لا حاجة لإضافة دومين ولا لـ Google.)
3. Build ← Firestore Database ← Create database ← اختر أي موقع ← Start in production mode ← Create.
4. تبويب Rules ← امسح كل شي والصق هذا ← Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{u} {
      allow read, write: if request.auth.uid == u;
      match /items/{i} { allow read, write: if request.auth.uid == u; }
    }
    match /usernames/{n} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }
    match /chats/{c} {
      allow read: if request.auth != null && (resource == null || request.auth.uid in resource.data.m);
      allow create: if request.auth.uid in request.resource.data.m
                    && request.resource.data.m.size() == 2
                    && request.resource.data.by == request.auth.uid
                    && request.resource.data.st == 'p';
      allow update: if request.auth.uid in resource.data.m
                    && request.resource.data.m == resource.data.m
                    && request.resource.data.by == resource.data.by
                    && (request.resource.data.st == resource.data.st || request.auth.uid != resource.data.by);
      allow delete: if request.auth.uid in resource.data.m;
      match /messages/{x} {
        allow read, delete: if request.auth.uid in get(/databases/$(db)/documents/chats/$(c)).data.m;
        allow create: if request.auth.uid in get(/databases/$(db)/documents/chats/$(c)).data.m
                      && get(/databases/$(db)/documents/chats/$(c)).data.st == 'ok'
                      && request.resource.data.f == request.auth.uid;
      }
    }
  }
}
```

5. الترس ⚙️ ← Project settings ← تحت "Your apps" اضغط أيقونة الويب `</>` ← اكتب أي اسم ← Register app ← انسخ الكتلة اللي تبدأ بـ const firebaseConfig = { ... }

## ج) اربط التطبيق
افتح رابط تطبيقك ← ⚙️ ← الصق الكتلة في خانة Firebase ← "حفظ الإعداد". بعدها يطلع لك دخول / حساب جديد.

**لأصدقائك:** من ⚙️ اضغط "🔗 نسخ رابط دعوة" وأرسله لهم. الرابط يحمل الإعداد، فيفتحونه ويسجلون يوزر وكلمة مرور بدون أي إعداد.
(أو الصق الكتلة داخل `DEFAULT_CFG` في أول سكربت بـ index.html قبل ما ترفع الموقع، وبعدها الرابط العادي يكفي.)

## الصور بالذكاء الاصطناعي
تبويب "الذكاء" ← 🎨 صور ← اكتب الوصف. مجاني بدون مفتاح، ومع مفتاح Gemini تكون الجودة أفضل.

## كيف تشتغل الدردشة
- سجّل حساب بيوزر وكلمة مرور. اليوزر 3-20 حرف إنجليزي صغير أو أرقام أو _
- من تبويب "دردشة" اكتب يوزر صديقك واضغط إضافة، فيوصله **طلب صداقة**.
- ما تبدأ المحادثة إلا بعد ما يقبل. يقدر يرفض، وأي طرف يقدر يحذف الصداقة والمحادثة.
- المزامنة تلقائية: أي ملاحظة أو وجبة تنحفظ وتنتقل لباقي أجهزتك فوراً، وتشتغل بدون إنترنت وتتزامن لما يرجع.
- ⚠️ ما في استعادة لكلمة المرور (لأنه ما في إيميل حقيقي). تقدر تغيّرها من ⚙️ وأنت داخل.
- لو دخل حسابان مختلفان على نفس الجهاز، ما تختلط بياناتهم.

## الذكاء الاصطناعي
- النص يشتغل بدون مفتاح (خدمة مجانية قد تكون مشغولة أحياناً).
- الصور وتحليل الأكل بالصورة تحتاج مفتاح Gemini مجاني من aistudio.google.com/apikey، تلصقه في ⚙️ مرة وحدة. المفاتيح تبقى على جهازك ولا تُزامن.

## ملاحظة للي كان يستخدم النسخة القديمة
الحسابات السابقة كانت بـ Google، وهذه النسخة بيوزر وكلمة مرور، فهي حسابات جديدة ولا تنتقل بياناتها تلقائياً. انسخ ملاحظاتك المهمة من النسخة القديمة قبل ما تتركها. من الآن فصاعداً تقدر تأخذ نسخة احتياطية JSON واستيرادها من ⚙️.
