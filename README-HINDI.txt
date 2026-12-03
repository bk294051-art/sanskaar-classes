SANSKAAR CLASSES — VERSION 2.0
Student Portal + Admin Portal | Hindi setup guide

महत्वपूर्ण:
यह एक Firebase-connected starter portal है। इसे लाइव करने से पहले नीचे के सेटअप पूरे करें।
आपका WhatsApp नंबर: 7631372691
पता: लखीसराय, बिहार
Logo: आप अपना लोगो बाद में भेजेंगे।

A. ZIP खोलें
1. ZIP को Windows में Right Click > Extract All करें।
2. निकले हुए Sanskaar_Classes_V2 फ़ोल्डर में index.html और firestore.rules होंगे।

B. Firebase प्रोजेक्ट
1. https://console.firebase.google.com/ खोलें और अपने Google खाते से लॉगिन करें।
2. Add project > प्रोजेक्ट का नाम Sanskaar Classes रखें।
3. Project बन जाने पर Project Overview में Web (</>) आइकन दबाएँ।
4. App nickname दें और Register app करें।
5. Firebase config में apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId दिखेंगे।
6. index.html को Notepad/VS Code में खोलें। नीचे firebaseConfig में PASTE_ वाले मान अपने असली मानों से बदलें।
   ध्यान दें: Firebase web config सामान्यतः सार्वजनिक client config है; सुरक्षा Firestore Rules और Authentication से आती है। Service account/private keys कभी HTML में न डालें।

C. मोबाइल + पासवर्ड लॉगिन सक्षम करें
1. Firebase Console > Authentication > Get started.
2. Sign-in method > Email/Password > Enable > Save.
3. इस starter में मोबाइल नंबर को आंतरिक login email (10-digit-number@sanskaar-login.com) में बदला जाता है। विद्यार्थी को ईमेल की जरूरत नहीं; मोबाइल और पासवर्ड से लॉगिन करेगा।
4. यह फोन नंबर की ownership verify नहीं करता, क्योंकि SMS OTP नहीं है। इसलिए केवल परिचित/विश्वसनीय विद्यार्थियों को नंबर दें और मजबूत पासवर्ड रखें।

D. Firestore database
1. Firebase Console > Build > Firestore Database > Create database.
2. Production mode चुनें।
3. Location चुनें (एक बार चुने जाने पर बदलना कठिन है; भारत के निकट उपलब्ध location चुनें)।
4. Create database दबाएँ।
5. Firestore > Rules में firestore.rules की पूरी सामग्री paste करें।
6. Rules में PASTE_ADMIN_UID_HERE को अपने Admin के Auth UID से बदलें। Publish करें।

E. Admin account बनाना
1. वेबसाइट को पहले local खोलें या अस्थायी deploy करें।
2. Register tab से अपने लिए एक account बनाएँ: नाम BAMBAM SIR, मोबाइल अपना admin mobile, class कोई भी चुनें।
3. Firebase Console > Authentication > Users में अपना नया user खोलें और उसका UID copy करें।
4. index.html के ऊपर script में ADMIN_UID = "PASTE_ADMIN_UID_HERE" को उसी UID से बदलें।
5. firestore.rules में भी यही UID डालकर Rules फिर Publish करें।
6. अब उसी मोबाइल और पासवर्ड से लॉगिन करने पर Admin Panel खुलेगा।
7. अन्य सभी नए रजिस्ट्रेशन Student रहेंगे। किसी को Admin बनाने के लिए केवल वेबसाइट के profile field को बदलना पर्याप्त नहीं है; Rules में UID ही admin अधिकार नियंत्रित करता है।

F. Netlify पर लाइव करें
1. https://app.netlify.com/ पर लॉगिन करें।
2. Add new project / Add new site > Deploy manually चुनें।
3. वह फ़ोल्डर drag-drop करें जिसमें index.html सीधे मौजूद हो।
4. Netlify एक live URL देगा। Site settings में site name बदल सकते हैं।
5. उसी URL को मोबाइल पर खोलकर परीक्षण करें।

G. उपयोग कैसे करें
Admin:
- Admin लॉगिन करें।
- PDF Notes में Google Drive का share link डालें। Drive में PDF खोलें > Share > General access: Anyone with the link (Viewer) रखें, अगर आप चाहते हैं कि सभी logged-in विद्यार्थी लिंक खोल सकें।
- MCQ test बनाने के लिए हर प्रश्न अलग लाइन में लिखें:
  प्रश्न|विकल्प1|विकल्प2|विकल्प3|विकल्प4|सही विकल्प नंबर
  उदाहरण:
  2+2 कितना? | 3 | 4 | 5 | 6 | 2
- Attendance में विद्यार्थी का 10 अंकों का मोबाइल, तारीख और स्थिति भरें।

Student:
- मोबाइल नंबर और पासवर्ड से लॉगिन।
- Notes, Tests, Results और Attendance देख सकता है।
- टेस्ट जमा करने पर उसका स्कोर Firestore में सेव होता है।

महत्वपूर्ण सीमाएँ / अगले सुधार:
- यह V2 starter है; attendance entry फिलहाल मोबाइल नंबर से है और date-wise records दिखते हैं।
- फोन नंबर का OTP verification नहीं है।
- PDF फाइलें वेबसाइट पर upload नहीं होतीं; Google Drive share links रखे जाते हैं।
- बड़े उपयोग, privacy requirements, बेहतर role management, audit logs और मजबूत test scheduling के लिए आगे Cloud Functions/verified admin backend उपयोग करें।
- Firebase/Netlify के free tiers की quotas और policies बदल सकती हैं; usage बढ़ने पर billing/limits जाँचें।
- किसी भी real student data को डालने से पहले test accounts से पूरी जाँच करें और Firestore Rules को खुला (allow read, write: if true) कभी न रखें।

Troubleshooting:
- Firebase config error: config के सभी छह fields सही कॉपी करें।
- Login fail: Authentication में Email/Password enabled होना चाहिए।
- Permission denied: firestore.rules में सही Admin UID डालें और Publish करें।
- Admin panel न खुले: index.html के ADMIN_UID और Firestore Rules में UID एक जैसा होना चाहिए।
