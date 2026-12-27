# NEXT IT NEWS STUDIO

এটি একটি প্রাথমিক Android Studio/Kotlin প্রজেক্ট।

## এই সংস্করণে যা কাজ করবে
- Android ফোনের পেছনের ক্যামেরার প্রিভিউ
- নিউজের শিরোনাম ও রিপোর্টারের নাম লেখা
- প্রিভিউতে LIVE / JUST IN এবং শিরোনাম দেখানো
- MP4 ভিডিও রেকর্ড করে ফোনের Movies/NEXT IT News Studio ফোল্ডারে সংরক্ষণ
- শেষ ভিডিও অন্য অ্যাপে শেয়ার

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এই সংস্করণে ক্যামেরার ভিডিও আলাদাভাবে রেকর্ড হয়। প্রিভিউতে দেখানো LIVE ব্যানার, শিরোনাম ও রিপোর্টারের লেখা সংরক্ষিত MP4 ভিডিওর ওপর স্থায়ীভাবে বসে না। ভিডিওতে লেখা স্থায়ীভাবে যুক্ত করতে পরবর্তী সংস্করণে ভিডিও-компোজিটিং/એન્કોડিং ফিচার যোগ করতে হবে।

## GitHub থেকে APK তৈরি
1. ZIP ফাইলটি Extract করুন।
2. সব ফাইল GitHub-এর একটি নতুন repository-তে Upload করুন; `.github/workflows/build.yml`-সহ সব ফাইল রাখতে হবে।
3. Repository-এর Actions ট্যাবে যান।
4. `Build NEXT IT NEWS STUDIO APK` workflow নির্বাচন করে `Run workflow` চাপুন।
5. Build সফল হলে workflow run খুলে নিচের Artifacts থেকে `NEXT-IT-NEWS-STUDIO-APK` ডাউনলোড করুন।
6. ZIP খুলে `app-debug.apk` Android ফোনে ইনস্টল করুন।

## দরকারি তথ্য
- Package: `com.nextit.newsstudio`
- Minimum Android: Android 10 (API 29)
- Build: Gradle + Android Gradle Plugin
