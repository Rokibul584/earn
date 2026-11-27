# UPAZILA EXPRESS Android (WebView)

এটি UPAZILA EXPRESS ওয়েবসাইটের Android WebView অ্যাপের Android Studio source project।

- App name: UPAZILA EXPRESS
- Package: `com.upazilaexpress.app`
- Website: https://jbexpress.vercel.app/
- Backend: বিদ্যমান Supabase (ওয়েবসাইটের configuration অনুযায়ী)
- Minimum Android: 6.0 (API 23)
- Build: Android Studio / Gradle, JDK 17

## Android Studio থেকে APK তৈরি

1. ZIP extract করুন।
2. Android Studio → **Open** → extract করা `UPAZILA-EXPRESS-Android` ফোল্ডার নির্বাচন করুন।
3. Gradle sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন। প্রথমবার Android SDK Platform 35 ও Gradle plugin download হতে পারে।
4. ফোন USB debugging দিয়ে যুক্ত করে **Run** চাপুন, অথবা Build → Build APK(s) নির্বাচন করুন।
5. Debug APK সাধারণত `app/build/outputs/apk/debug/app-debug.apk`-এ তৈরি হবে।
6. বিতরণের জন্য Build → Generate Signed Bundle / APK → APK দিয়ে নিজের release keystore তৈরি করে signed APK বানান। Keystore নিরাপদে সংরক্ষণ করুন।

## অন্তর্ভুক্ত সুবিধা

- বর্তমান ওয়েবসাইট WebView-তে খোলে
- JavaScript ও DOM storage
- WebView geolocation permission (ব্যবহারকারী অনুমতি দিলে)
- HTML file upload picker
- Android Back button
- tel/mailto/maps/অন্যান্য বাইরের HTTPS লিংক বাইরের অ্যাপে খোলে
- HTTPS-only navigation policy; mixed content বন্ধ

## গুরুত্বপূর্ণ সীমাবদ্ধতা ও পরীক্ষার বিষয়

- এটি WebView shell; Customer, Rider ও Admin-এর আসল ফিচার ওয়েবসাইট ও Supabase-এ যেভাবে কাজ করে সেভাবেই কাজ করবে।
- Rider-এর GPS পেতে অ্যাপ foreground-এ খোলা থাকতে হবে। Background/বন্ধ অবস্থায় tracking এই প্রাথমিক সংস্করণে নেই।
- Firebase push notification এই সংস্করণে যুক্ত নয়।
- Camera/file upload, GPS, login session, order tracking, এবং Admin/Rider role access বাস্তব Android ফোনে পরীক্ষা করতে হবে।
- `jbexpress.vercel.app` ছাড়া অন্য HTTPS সাইটের navigation বাইরের browser-এ পাঠানো হয়। নতুন trusted domain যোগ করতে হলে MainActivity.kt-এর allowlist আপডেট করুন।
- Supabase secret/service-role key কখনো Android অ্যাপে রাখবেন না। ওয়েবসাইটে public/publishable বা anon key ব্যবহার এবং Supabase RLS policy সঠিকভাবে চালু থাকা জরুরি।

## বর্তমান অবস্থা

এটি Android Studio source project, ready-made APK নয়। এই build environment-এ Android SDK/Gradle ইনস্টল নেই, তাই এখানে APK compile ও device-test করা হয়নি।
