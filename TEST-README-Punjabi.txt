Punjabi Samaan Record – Version 13 Security & Restore Test

ਇਹ Test Build ਹੈ। Live GitHub Pages ਐਪ ਨਹੀਂ ਬਦਲੀ।

Version 13 ਵਿੱਚ:
1. Backup import ਤੋਂ ਪਹਿਲਾਂ JSON structure, record object, unique ID, items, deletedRecords, customItems ਅਤੇ activityLog validation।
2. Restore ਤੋਂ ਪਹਿਲਾਂ Local Storage values ਦਾ snapshot ਅਤੇ Recovery snapshot।
3. Existing Records ਨਾਲ merge; timestamp ਅਨੁਸਾਰ newer record update; equal timestamp ਅਤੇ different content ਹੋਣ ਤੇ conflict copy।
4. Deleted records ਨੂੰ import ਕੀਤੇ active records ਉੱਤੇ ਤਰਜੀਹ।
5. Conflict copies Backup/Share export ਅਤੇ Recovery snapshot ਵਿੱਚ ਰੱਖੀਆਂ।
6. Restore success/failure status ਅਤੇ best-effort rollback।
7. Firebase Rules reference ਵੱਖਰੀ ਫਾਈਲ ਵਿੱਚ।

ਜ਼ਰੂਰੀ ਟੈਸਟ (ਇਹ ਹਾਲੇ live ਨਹੀਂ ਕੀਤੇ):
A. Phone 1 ਅਤੇ Phone 2 ਦੋਵਾਂ ਵਿੱਚ ਵੱਖਰਾ JSON Backup ਬਣਾਓ। ਦੋਵੇਂ ਫਾਈਲਾਂ ਵੱਖਰੀਆਂ ਥਾਵਾਂ ਤੇ ਸੰਭਾਲੋ।
B. Duplicate/test records ਨਾਲ import: valid backup, malformed JSON, duplicate IDs, missing IDs, empty arrays, older timestamp, newer timestamp, equal timestamp conflict।
C. Restore fail simulation: storage quota/full device ਵਾਲੀ ਸਥਿਤੀ ਨੂੰ production data ਨਾਲ ਨਾ ਅਜ਼ਮਾਓ।
D. Firebase: sign-out access denied; unknown UID denied; two approved UIDs can read/write; unrelated collections denied।
E. ਦੋ phones: Phone A record create; Phone B receive; B edit; A receive; offline edit on both; reconnect one at a time; verify conflicts/deletions/activities/custom items; ensure no lost data.
F. Return totals, multiple handovers, recently deleted 30-day retention, QR privacy (phone number excluded), PDF/PNG, manual backup and recovery.
G. Restore ਤੋਂ ਬਾਅਦ records, trash, activity, custom items ਅਤੇ conflict archive compare ਕਰੋ।

ਮਹੱਤਵਪੂਰਨ ਹੱਦਾਂ:
- ZIP ਅਤੇ JavaScript syntax checks browser/Firebase tests ਨਹੀਂ ਹਨ।
- LocalStorage rollback best-effort ਹੈ, atomic guarantee ਨਹੀਂ। Browser crash, device failure ਜਾਂ storage quota exhaustion ਵਿੱਚ Manual Backup ਹੀ ਵਾਧੂ ਸੁਰੱਖਿਆ ਹੈ।
- Current cloud logic ਵਿੱਚ latest timestamp based merge ਹੈ; simultaneous edits ਅਤੇ delete-vs-edit races ਲਈ ਪੂਰੀ production-grade conflict resolution ਸਾਬਤ ਨਹੀਂ।
- Firebase Rules client-side HTML ਵਿੱਚ ਨਹੀਂ ਬਦਲਦੀਆਂ; Firebase Console ਵਿੱਚ Published Rules ਖੁਦ verify ਕਰਨੀਆਂ ਹਨ।
- Live deployment ਤੋਂ ਪਹਿਲਾਂ ਦੋਵੇਂ phones ਦੇ backups ਅਤੇ full test results ਲਾਜ਼ਮੀ ਹਨ।
