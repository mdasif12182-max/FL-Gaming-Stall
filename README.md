# ⚡ Apple Gaming Stall 10

## GitHub Pages-এ আপলোড

1. ZIP ফাইলটি আনজিপ করো।
2. GitHub repository-র root-এ সব ফাইল আপলোড করো (`index.html`, `config.js` যেন root-এ থাকে)।
3. **Settings → Pages → Deploy from a branch → main → / (root) → Save** নির্বাচন করো।

## Firebase Online Server চালু করা

এই সাইটে Firebase Authentication (anonymous) এবং Cloud Firestore ব্যবহার করা হয়েছে। Firebase Project তৈরি করে নিচের ধাপগুলো সম্পন্ন করো:

1. https://console.firebase.google.com/ থেকে একটি Firebase project তৈরি করো।
2. **Project settings → General → Your apps → Web app** থেকে Firebase config কপি করো।
3. `config.js` খুলে `apiKey`, `authDomain`, `projectId`, `appId`-এর placeholder-গুলো নিজের config দিয়ে বদলাও।
4. Firebase Console → **Authentication → Sign-in method** থেকে **Anonymous** চালু করো।
5. **Firestore Database → Create database** থেকে Firestore চালু করো।
6. Firestore → **Rules**-এ নিচের rules বসিয়ে **Publish** করো।
7. `config.js`-সহ সব ফাইল GitHub Pages-এ আবার আপলোড করো। সাইট HTTPS-এ খুলে পরীক্ষা করো।

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /games/{gameId} {
      allow read: if true;
      allow create: if request.auth != null
        && request.resource.data.keys().hasOnly(['name', 'author', 'code', 'time'])
        && request.resource.data.name is string
        && request.resource.data.name.size() > 0
        && request.resource.data.name.size() <= 50
        && request.resource.data.author is string
        && request.resource.data.author.size() > 0
        && request.resource.data.author.size() <= 30
        && request.resource.data.code is string
        && request.resource.data.code.size() <= 700000
        && request.resource.data.time is number;
      allow update, delete: if false;
    }
  }
}
```

**নিরাপত্তা:** Anonymous sign-in চালু থাকলেও যে কেউ অ্যাকাউন্ট তৈরি করে গেম পোস্ট করতে পারে। তাই Firebase Console-এ usage/budget alert সেট করো এবং অপ্রয়োজনীয় পোস্ট নিয়মিত পরীক্ষা করো। Rules-এ update/delete বন্ধ রাখা হয়েছে। API key ওয়েব অ্যাপে দৃশ্যমান থাকে; নিরাপত্তা Firestore Rules দিয়ে নিয়ন্ত্রণ করতে হবে।

## ফোনে ইনস্টল

Android Chrome-এ সাইট খোলো → মেনু (⋮) → **Add to Home screen / Install app**।

## লোকাল মোড

Firebase config placeholder থাকলে সাইট local mode-এ চলবে; পোস্ট শুধু সেই ব্রাউজারে থাকবে। Firebase config ঠিকমতো বসানো না থাকলে অনলাইন পোস্ট বন্ধ থাকবে এবং status message দেখাবে।
