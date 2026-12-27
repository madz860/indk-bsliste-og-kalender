# Vores app
Fælles indkøbsliste og kalender.

## 1. Firebase (gratis, gemmer og synkroniserer)
1. console.firebase.google.com → opret projekt.
2. Authentication → Sign-in method → slå Google til.
3. Firestore Database → opret database (europæisk region).
4. Rules → indsæt `firestore.rules`, skriv jeres to mails ind, tryk Publish.
5. Projektindstillinger → tilføj en Web-app → kopiér `firebaseConfig` ind i `config.js`
   (`export const firebaseConfig = { ... };`).
6. Authentication → Settings → Authorized domains → tilføj `madz860.github.io`.

## 2. GitHub Pages
Gør repository'et Public (eller brug GitHub Pro).
Settings → Pages → Deploy from a branch → `main` / root.
Appen ligger så på https://madz860.github.io/indk-bsliste-og-kalender/

## 3. På telefonen
Åbn linket, og vælg "Føj til hjemmeskærm".

## Backup
Data ligger i Firebase, men slettede ting er væk. Tryk "Hent backup" en gang imellem.
