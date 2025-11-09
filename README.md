نظام إدارة المدارس - جاهز للنشر على Vercel

كيفية التشغيل محليًا:
1. ثبت Node.js (v18+).
2. شغّل:
   npm install
   npm run dev
3. افتح http://localhost:5173

نشر على Vercel:
1. سجل دخولك إلى vercel.com
2. اختر "New Project" → Import Git Repository أو Upload Folder
3. ارفع هذا المجلد، Vercel سيقوم بتشغيل npm install و build تلقائيًا.
4. تأكد أنك فعلت Firestore وAuthentication (Email/Password) في Firebase Console.

ملاحظات أمان:
- مفاتيح Firebase موجودة في src/firebaseConfig.js — هذه المفاتيح تُستخدم في العميل ويجب ضبط قواعد Firestore Security Rules قبل الإنتاج.
