ਪੰਜਾਬੀ ਸਮਾਨ ਰਿਕਾਰਡ — Version 9 Test Build

ਇਹ ZIP ਸਿਰਫ਼ ਟੈਸਟ ਲਈ ਹੈ। Live GitHub App ਵਿੱਚ ਕੋਈ ਤਬਦੀਲੀ ਨਹੀਂ ਕੀਤੀ।

ਫੀਚਰ: V8 Dashboard, Handovers, Return Conditions, Recently Deleted, Conflict Archive, Recovery Backup; ਨਵਾਂ Item-wise Stock Ledger summary, local Admin Activity History (ਆਖਰੀ 200 ਕਾਰਵਾਈਆਂ), Light/Dark Mode.

Stock Ledger ਦੀ ਸੀਮਾ: ਇਹ ਸਰਗਰਮ ਰਿਕਾਰਡਾਂ ਦੀ ਜਾਰੀ ਮਾਤਰਾ, Good/Broken/Damaged/Lost ਅਤੇ ਬਾਕੀ ਮਾਤਰਾ ਜੋੜਦਾ ਹੈ। ਇਹ opening stock, purchases, transfers ਜਾਂ adjustments ਨਹੀਂ ਰੱਖਦਾ; ਇਸ ਲਈ ਅਸਲ warehouse stock balance ਨਹੀਂ ਦਿਖਾਉਂਦਾ। Deleted records ਇਸ ਰਿਪੋਰਟ ਤੋਂ ਬਾਹਰ ਹਨ।

Activity History ਇਸ ਡਿਵਾਈਸ ਦੇ local storage ਵਿੱਚ ਹੈ; Firebase ਰਾਹੀਂ ਦੂਜੇ Admin ਨੂੰ ਆਪਣੇ ਆਪ sync ਨਹੀਂ ਹੁੰਦੀ। JSON Backup/Share ਵਿੱਚ ਸ਼ਾਮਲ ਹੈ।

ਜਾਂਚ ਤੋਂ ਪਹਿਲਾਂ ਦੋਵੇਂ Admin ਫੋਨਾਂ ਦਾ ਵੱਖਰਾ Manual JSON Backup ਲਵੋ। ਦੋਵੇਂ ਫੋਨਾਂ ਅਤੇ Firebase 'ਤੇ ਪੂਰੀ ਜਾਂਚ ਤੋਂ ਪਹਿਲਾਂ ਇਸ ਨੂੰ Live app ਉੱਤੇ deploy ਨਾ ਕਰੋ।
