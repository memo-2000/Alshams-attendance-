Alshams Alshams Attendance (Firebase) — خطوات التشغيل
1) console.firebase.google.com > Add project (Spark المجاني كفاية).
2) Build > Authentication > Get started > Sign-in method > فعّل Email/Password.
3) Build > Firestore Database > Create database (production mode) > اختار أقرب Region.
4) Firestore > Rules > امسح الموجود والصق محتوى firestore.rules > Publish.
5) Project settings > General > Your apps > Web (</>) > Register app > انسخ firebaseConfig (apiKey, authDomain, projectId, appId) والصقهم في أول index.html مكان PASTE.
6) أول حساب مدير (مرة واحدة):
   أ) Authentication > Users > Add user (إيميلك + كلمة سر) وانسخ الـ User UID.
   ب) Firestore > Start collection اسمها users > Document ID = الـ UID > الحقول: email (string) ، name (string) ، role = admin (string) ، kind = ثابت (string) ، siteId = "" (string) ، deviceId = "" (string).
7) Authentication > Settings > Authorized domains > أضف دومين الاستضافة (مثلا اسمك.github.io).
8) ارفع محتويات مجلد app على GitHub Pages، وسجّل الدخول بحساب المدير: من «الإدارة» أضف الموقع (وإنت واقف فيه) ثم أضف الموظفين.
