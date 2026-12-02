# Expense Ledger – Android app

Ningalude Excel Expense Ledger-nte Android version. Ella data-yum phone-il thanne save aakum (internet venda).

## Option A – GitHub vazhi APK (computer-il onnum install cheyyenda)
1. github.com-il sign in cheythu oru puthiya repository undaakkuka (eg. `expense-ledger`).
2. "uploading an existing file" click cheythu ee folder-ile ella files-um folders-um (`.github` folder um) drag cheythu idukka → **Commit changes**.
3. Repository-ile **Actions** tab → "Build APK" run aakunnathu kaanaam (3–5 minute).
4. Run theernnaal athil click cheythu, thaazhe **Artifacts** → `ExpenseLedger-apk` download cheyyuka. Zip open cheythaal `app-release.apk` kittum.
5. APK phone-il copy cheythu open cheyyuka. "Install unknown apps" allow cheyyaan chodichaal allow kodukkuka.

## Option B – Android Studio
1. Android Studio-yil **File → Open** → ee `ExpenseLedger` folder.
2. Sync theernnaal **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. APK: `app/build/outputs/apk/`.

## Note
- Backup: app-ile Setup → **Save backup** → file phone-ile *Downloads*-il varum. App uninstall cheythaal data pokum, athukondu idakku backup edukkuka.
- Ee APK debug key vechu sign cheythathaanu – sontham phone-il install cheyyaan mathi. Play Store-il idaan sontham signing key venam.
