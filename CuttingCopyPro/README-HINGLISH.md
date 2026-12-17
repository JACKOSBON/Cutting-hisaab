# Cutting Copy Pro — Setup (iPhone-friendly)

## ZIP mein kya hai
- `index.html`: redesigned professional mobile app. JSON import/upload system poori tarah remove hai.
- `backend/Code.gs`: Google Sheets backend with password hashing, short-lived session token, validation, and server-side calculations.
- `package.json` + `capacitor.config.json`: Capacitor project configuration for iOS packaging.

## 1) Naya Google Sheets database banao
1. iPhone Safari mein `https://script.google.com` kholo aur New project banao.
2. Project ka naam `Cutting Copy Pro Backend` rakho.
3. Is ZIP ke `backend/Code.gs` ka poora code editor mein paste karke Save karo.
4. Function dropdown se `initializeDatabase` select karke Run karo. Permissions maange to apne Google account se authorize karo. Execution log mein spreadsheet URL milega. Isse naya Google Sheets database banega.
5. Function dropdown se `setInitialPassword` select karke Run karo. Initial password `0535` hai. Isse pehle backend source ko public GitHub repository mein upload mat karna, kyunki setup helper mein password likha hai. Private repository use karo; behtar hai setup ke baad helper function hata kar Save kar do.
6. Deploy → New deployment → type `Web app` → Execute as `Me` → Who has access `Anyone` → Deploy. Web app URL copy karo. Backend har API request par token verify karta hai; public URL ko secret mat samajhna.

## 2) App ko backend se connect karo
1. App ko HTTPS hosting par upload/open karo.
2. Login screen par `Google Apps Script Web App URL` field mein deployment URL paste karo.
3. `Save backend URL` dabao. URL is device par save ho jayega.
4. Ab master password daal kar login karo.

## 3) iPhone par test
- App HTTPS hosting par kholkar master password se login karo.
- Owners, Sizes aur Colors pehle Masters tab mein add karo.
- New Cutting tab mein entry save karke dashboard/records verify karo.
- Payment add karke owner balance check karo.

## 4) GitHub se iOS IPA build
1. Is ZIP ko extract karke GitHub par repository mein upload karo. Repository **Private** rakho, kyunki backend setup helper mein password hai.
2. GitHub repository ke Actions tab mein `Build iOS IPA (unsigned)` workflow run hone do. Push to main/master par bhi workflow chalega.
3. Workflow complete hone par run ke Artifacts section se `CuttingCopyPro-unsigned-IPA` download karo.

**Important:** GitHub Actions yahan unsigned IPA banata hai. Unsigned IPA ko iPhone par seedha install nahi kar sakte. Install/TestFlight/App Store ke liye Apple signing certificate aur provisioning profile chahiye. Signed build ke liye Apple Developer signing setup aur GitHub Secrets configure karne honge. iPhone-only workflow se signed IPA automatically guarantee nahi hoti.

## Security notes / limitations
- Password plain text mein browser storage mein save nahi hota. Backend salted SHA-256 hash check karta hai; app session token sessionStorage mein rehta hai. Initial password 0535 bahut weak hai; financial data ke liye ise baad mein strong password se badlo. Login token CacheService expiry ke baad dobara login karna padega.
- Apps Script Web App public endpoint hai, lekin har data operation ko valid session token chahiye. Google Apps Script quotas aur cache eviction ki wajah se kabhi-kabhi relogin zaroori hoga.
- Apps Script ContentService cross-origin behavior hosting/browser ke hisaab se test karna zaroori hai. Agar Safari fetch/CORS issue de, production build ke liye same-origin proxy/backend hosting chahiye.
- Photo scanner ko is version mein deliberately include nahi kiya: Gemini/API key secure backend setup aur photo-scanner prompt ke bina AI scan ko functional kehna unsafe hota. Manual cutting entry, records, payments, masters aur dashboard included hain.
- Ye starter implementation hai. Deployment se pehle test spreadsheet mein test data ke saath verify karein. Google Sheet ko regularly backup karein.
