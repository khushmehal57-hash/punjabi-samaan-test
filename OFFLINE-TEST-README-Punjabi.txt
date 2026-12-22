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


ਸੁਧਾਰ v15.1: JavaScript ਵਿੱਚ $ DOM helper ਨੂੰ applyTheme() ਤੋਂ ਪਹਿਲਾਂ initialize ਕੀਤਾ ਗਿਆ ਹੈ। ਪਿਛਲੇ v15 ਵਿੱਚ ਇਸ ਕ੍ਰਮ ਕਾਰਨ initialization ਸਮੇਂ ReferenceError ਆਉਂਦਾ ਸੀ ਅਤੇ ਸਾਰੇ UI actions ਰੁਕ ਜਾਂਦੇ ਸਨ। Service Worker cache version ਵੀ ਵਧਾਇਆ ਗਿਆ ਹੈ।


ਵਰਜਨ 15.2 ਦੇ ਬਦਲਾਅ:
- ਜਾਰੀ ਮਾਤਰਾ ਅਤੇ ਬਚਿਆ ਸਮਾਨ: 1 ਤੋਂ 500 ਤੱਕ Dropdown।
- Pending ਸਮਾਨ ਲਈ Pending / Done (Not Pending) ਚੋਣ; Done ਕਰਨ ਨਾਲ ਸਿਰਫ਼ Pending ਸੂਚੀ ਤੋਂ ਲੁਕਦਾ ਹੈ, ਮੂਲ ਬਾਕੀ ਮਾਤਰਾ ਨਹੀਂ ਬਦਲਦੀ। Done ਨੂੰ ਮੁੜ Pending ਵੀ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ।
- ਇੱਕੋ ਗਾਹਕ/ਫੰਕਸ਼ਨ ਦੀਆਂ ਵੱਖਰੀਆਂ Hand-over ਐਂਟਰੀਆਂ ਮਿਤੀ ਅਨੁਸਾਰ ਇੱਕ ਗਰੁੱਪ ਵਿੱਚ ਦਿਖਦੀਆਂ ਹਨ।
- ਸਾਰੀਆਂ ਮਿਤੀਆਂ ਦੀਆਂ ਜਾਰੀ ਮਾਤਰਾਵਾਂ ਜੋੜ ਕੇ Customer Summary PNG ਬਣਦੀ ਹੈ।
- Firebase Sync ਬੰਦ ਹੈ; ਇਹ ਸਥਾਨਕ Offline Test Build ਹੈ।
