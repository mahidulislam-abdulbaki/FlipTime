# Flip Time

<p align="center">
  <img src="design/logo.svg" width="128" alt="Flip Time logo" />
</p>

একটি সুন্দর ফ্লিপ ক্লক Android অ্যাপ। বড় ধূসর অঙ্কগুলো বদলালে ফ্লিপ হয়ে নতুন সময় দেখায়। সাথে থাকে তারিখ, বারের নাম, AM/PM এবং সেকেন্ড।

**ডেভেলপার:** মাহিদুল ইসলাম আব্দুল বাকি

## বৈশিষ্ট্য
- ঘণ্টা ও মিনিটের জন্য ফ্লিপ অ্যানিমেশন
- তারিখ, বারের নাম, AM/PM ও সেকেন্ড
- পোর্ট্রেট ও ল্যান্ডস্কেপ, দুই অবস্থাতেই মানানসই
- স্ক্রিন সবসময় চালু থাকে
- ইন্টারনেট ছাড়াই চলে

## প্রজেক্ট কাঠামো
- `app/src/main/assets/index.html` – ফ্লিপ ক্লকের মূল ওয়েব কোড, WebView-তে চলে
- `app/src/main/java/com/mahidul/fliptime/MainActivity.kt` – অ্যাপের এন্ট্রি পয়েন্ট
- `app/src/main/res/drawable/` – অ্যাপ আইকনের ভেক্টর লোগো
- `design/logo.svg` – লোগোর SVG সংস্করণ

## চালানোর নিয়ম
1. Android Studio (Hedgehog বা নতুন) খুলুন।
2. **File → Open** করে `FlipTime` ফোল্ডার বেছে নিন।
3. Gradle sync শেষ হলে **Run ▶** চাপুন।

Gradle wrapper এই জিপে নেই। Android Studio প্রথমবার খোলার সময় নিজেই তৈরি করে নেয়।

## APK বানানো
```bash
gradle assembleDebug
```
APK পাওয়া যাবে `app/build/outputs/apk/debug/` ফোল্ডারে।

## GitHub-এ আপলোড
```bash
cd FlipTime
git init
git add .
git commit -m "Initial commit: Flip Time Android app"
git branch -M main
git remote add origin https://github.com/<your-username>/FlipTime.git
git push -u origin main
```

Push করার পর GitHub Actions নিজে থেকে debug APK বানিয়ে **Actions** ট্যাবে আর্টিফ্যাক্ট হিসেবে রাখবে।

## লাইসেন্স
MIT। বিস্তারিত `LICENSE` ফাইলে।
