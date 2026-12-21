# Daily Production Report — Android APK

এটি তোমার Production Report HTML-কে Android অ্যাপের মধ্যে চালানোর জন্য তৈরি করা Android project। WhatsApp বাটন চাপলে ফোনের WhatsApp/উপযুক্ত অ্যাপ খুলবে; রিপোর্টটি দেখে Send চাপতে হবে।

## GitHub থেকে APK তৈরি

1. এই ZIP Extract করো।
2. GitHub-এ নতুন repository তৈরি করো (যেমন `production-report-android`)।
3. ZIP-এর ভেতরের সব ফাইল ও `.github` folder-সহ repository-তে upload করো।
4. `Settings → Actions → General`-এ Actions enabled আছে নিশ্চিত করো।
5. `Actions` tab খুলে `Build Android APK` workflow নির্বাচন করে `Run workflow` চাপো। Push to `main` করলেও build স্বয়ংক্রিয়ভাবে চলবে।
6. Build শেষ হলে workflow run-এর নিচে `Artifacts` থেকে `Daily-Production-Report-APK` ডাউনলোড করো। ZIP extract করলে `app-debug.apk` পাবে।
7. APK Android ফোনে পাঠিয়ে install করো। ফোনে অনুমতি চাইলে “Install unknown apps” অনুমতি দিতে হবে।

## নোট

- এটি debug APK; নিজের ফোনে পরীক্ষা/ব্যবহারের জন্য। Google Play Store-এ প্রকাশের জন্য আলাদা signed release build প্রয়োজন।
- App ID: `com.upapparel.productionreport`
- Source HTML: `app/src/main/assets/index.html`
