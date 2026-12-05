# MahaOffice PRO+ — GitHub Auto-APK & GitHub Pages Package (v2.0.2)

**Developer:** MahaIndustries (Pro Ankit Sharma) | **Contact:** 7500343487

## 1. GitHub Par Upload Karke APK Kaise Banayein (3 Easy Steps)
1. Is ZIP ko extract karein aur saari files/folders (`index.html`, `privacy-policy.html`, `android/`, `.github/`) apne GitHub repository (`ankitsharma143/MahaOffice`) ke **root** mein upload/push karein.
2. GitHub repo mein upar **Actions** tab kholein → **Build MahaOffice PRO+ APK** apne aap run hona shuru ho jayega (ya **Run workflow** dabayein).
3. 2–3 minute mein green tick (✓) aate hi run par click karein aur neeche **Artifacts → MahaOffice-PRO-APK** se apni `.apk` download kar lein!

## 2. PhonePe Appstore (Indus Appstore) Ke Liye Signed Release APK
PhonePe Store par upload karne ke liye apna `.jks` keystore 1 baar GitHub Secrets mein save karein:
- Repo → **Settings → Secrets and variables → Actions → New repository secret**:
  - `KEYSTORE_BASE64` — Apne `.jks` file ka Base64 text (`base64 -w 0 my-key.jks`)
  - `KEYSTORE_PASSWORD` — Keystore password
  - `KEY_ALIAS` — Key alias name
  - `KEY_PASSWORD` — Key password
- Agli baar Actions run hote hi **PhonePe Store ready signed `MahaOffice-PRO-v2.0.2-signed.apk`** ban jayega!

## 3. GitHub Pages Live Web App & Auto-Update
- Repo → **Settings → Pages → Branch: `main` / `(root)` → Save**.
- Jab bhi aap root `index.html` update karenge, aapki live website aur v2.0.2 Android APK dono apne aap update ho jayenge!
