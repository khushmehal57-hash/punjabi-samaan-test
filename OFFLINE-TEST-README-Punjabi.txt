ਪੰਜਾਬੀ ਸਮਾਨ ਰਿਕਾਰਡ – Offline Test Build v15

ਇਹ ਇੱਕ ਵੱਖਰੀ ਟੈਸਟ ਕਾਪੀ ਹੈ। Live App ਜਾਂ GitHub main branch ਵਿੱਚ ਕੋਈ ਬਦਲਾਅ ਨਹੀਂ ਕੀਤਾ ਗਿਆ।

ਇਸ Build ਵਿੱਚ:
- Firebase SDK, Firebase Login ਅਤੇ Cloud Sync ਕੋਡ ਹਟਾਇਆ/ਬੰਦ ਕੀਤਾ ਗਿਆ ਹੈ।
- ਸਥਾਨਕ LocalStorage ਰਿਕਾਰਡ, Manual JSON Backup/Restore ਅਤੇ Bluetooth/Share ਵਰਕਫਲੋ ਰੱਖੇ ਗਏ ਹਨ।
- Activity History ਅਤੇ Recovery Backup ਇਸੇ ਫੋਨ ਤੱਕ ਸੀਮਿਤ ਹਨ।
- ਦੋ Admin ਫੋਨਾਂ ਵਿਚਕਾਰ Automatic Sync ਨਹੀਂ ਹੈ।
- ਮੌਜੂਦਾ customer / item / return / ledger UI ਨੂੰ ਜਿਵੇਂ ਸੀ ਤਿਵੇਂ ਰੱਖਿਆ ਗਿਆ ਹੈ; ਇਸ Build ਵਿੱਚ ਨਵੇਂ feature ਦਾ ਦਾਅਵਾ ਨਹੀਂ।

ਟੈਸਟ ਤੋਂ ਪਹਿਲਾਂ:
1. ਆਪਣੇ ਮੌਜੂਦਾ ਫੋਨ ਤੋਂ Manual JSON Backup ਡਾਊਨਲੋਡ ਕਰੋ।
2. ਇਸ ZIP ਨੂੰ ਵੱਖਰੇ Test Folder / Test Hosting ਵਿੱਚ ਹੀ ਵਰਤੋ।
3. ਮੌਜੂਦਾ Live App ਨੂੰ ਇਸ ਨਾਲ overwrite ਨਾ ਕਰੋ।
4. Test Build ਦੇ LocalStorage ਨੂੰ Live App ਦੇ LocalStorage ਤੋਂ ਵੱਖਰਾ ਸਮਝੋ।
5. ZIP ਵਿੱਚ Firebase rules reference ਦਸਤਾਵੇਜ਼ ਸਿਰਫ਼ ਰੈਫਰੈਂਸ ਵਜੋਂ ਹੈ; ਇਸ Build ਵਿੱਚ Firebase ਨਹੀਂ ਚੱਲਦਾ।

ਇਹ ਟੈਸਟ ਪੈਕੇਜ ਹੈ, Production Approval ਨਹੀਂ। Android ਦੋ-ਫੋਨ ਟੈਸਟ ਇਸ ਵਾਤਾਵਰਣ ਵਿੱਚ ਨਹੀਂ ਕੀਤਾ ਗਿਆ।
