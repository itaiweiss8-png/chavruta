# לוח חברותות

## 1. השרת (Firebase)
1. נכנסים ל-console.firebase.google.com ויוצרים פרויקט.
2. Authentication ← Sign-in method ← מפעילים את Anonymous.
3. Firestore Database ← יוצרים מסד נתונים (production mode).
4. בלשונית Rules מדביקים את התוכן של `firestore.rules` ולוחצים Publish.
5. Project settings ← Your apps ← Web (`</>`). מעתיקים את apiKey, authDomain, projectId, appId לתוך `config.js`.

## 2. האתר (GitHub Pages)
1. יוצרים repository ציבורי ומעלים את כל הקבצים מהתיקייה.
2. Settings ← Pages ← Deploy from a branch ← main, תיקיית root.
3. אחרי כמה דקות האתר זמין בכתובת `https://USERNAME.github.io/REPO/`.

## 3. התקנה בטלפון
פותחים את הכתובת. באנדרואיד (Chrome): תפריט ← "הוסף למסך הבית". באייפון (Safari): שיתוף ← "הוסף למסך הבית".

## לתשומת לב
- כל מי שיש לו את הקישור רואה את השמות ומספרי הטלפון.
- הזיהוי הוא לפי המכשיר. מחיקת נתוני הדפדפן או מעבר לטלפון אחר יאבדו את האפשרות לערוך מודעות קודמות (אפשר למחוק אותן ידנית ב-Firebase Console).
