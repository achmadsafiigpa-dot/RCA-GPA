# Bedah Akar Masalah (RCA)

Tanpa konfigurasi, aplikasi jalan dalam mode lokal (data di browser, tanpa AI).

## Siapkan Firebase
1. Buat project di console.firebase.google.com, tambahkan Web app, salin konfigurasinya ke `index.html`.
2. Authentication: aktifkan penyedia Google.
3. Firestore: buat database (production mode). Ganti email di `firestore.rules`.
4. AI Logic: klik Get started, pilih Gemini Developer API. Cek kuota dan harga model.
5. App Check: daftarkan web app dengan reCAPTCHA Enterprise, isi domain `<project>.web.app` dan `<user>.github.io`, salin site key ke `index.html`.

## Deploy ke Firebase
    npm install -g firebase-tools
    firebase login
    firebase use --add
    firebase deploy

## Deploy ke GitHub Pages
1. Upload semua file ke repository.
2. Settings > Pages > Deploy from a branch > main / root.
3. Firebase Authentication > Settings > Authorized domains: tambahkan `<user>.github.io`.
4. Rules tetap dipasang lewat `firebase deploy --only firestore:rules`.
