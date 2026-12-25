# NOIR Planner – instalovatelná webová aplikace

## Co projekt obsahuje
- Responzivní české rozhraní v tmavém designu.
- Přihlášení přes Google pomocí Firebase Authentication.
- Úkoly a návyky ukládané do Cloud Firestore.
- Kalendářní přehled.
- PWA manifest, servisní worker a ikonu aplikace.

## Důležité před spuštěním
Aplikace není připojena k žádnému Firebase projektu. Pro skutečné Google přihlášení a synchronizaci je nutné vytvořit vlastní Firebase projekt a vložit jeho konfiguraci. Bez toho se aplikace záměrně nepřihlásí.

## Nastavení Firebase
1. Otevři https://console.firebase.google.com/ a vytvoř projekt.
2. V Authentication → Sign-in method zapni Google.
3. V Authentication → Settings → Authorized domains přidej doménu, na které aplikaci nasadíš.
4. V Project settings → General → Your apps přidej webovou aplikaci a zkopíruj její Firebase config.
5. V `index.html` nahraď hodnoty `DOPLN_API_KEY`, `DOPLN_PROJECT_ID` a `DOPLN_APP_ID` v objektu `firebaseConfig`.
6. Vytvoř databázi Firestore v produkčním režimu.
7. Vlož následující bezpečnostní pravidla do Firestore → Rules:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/planner/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Nasazení
Aplikace musí běžet přes HTTPS (nebo localhost při vývoji), aby fungovala instalace PWA a servisní worker. Můžeš ji nasadit například přes Firebase Hosting:
1. Nainstaluj Firebase CLI: `npm install -g firebase-tools`
2. Přihlas se: `firebase login`
3. V kořenové složce projektu spusť: `firebase init hosting` a vyber existující Firebase projekt.
4. Jako public directory zvol `.`; jako single-page app zvol `No`.
5. Nasazení: `firebase deploy --only hosting`

Po nasazení otevři HTTPS adresu v telefonu a použij nabídku prohlížeče „Přidat na plochu“ / „Instalovat aplikaci“.

## Poznámky k první verzi
- Úkoly a návyky se ukládají do jednoho dokumentu pro přihlášeného uživatele.
- Kalendář v této verzi zobrazuje datum; ukládání událostí a připomínky jsou připravené jako další rozšíření.
- Google přihlášení a cloudové ukládání začnou fungovat až po doplnění konfigurace a nastavení Firebase.
