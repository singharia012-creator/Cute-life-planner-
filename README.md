# Dreamy Plum 2027 — My Little Universe

A mobile-first personal planner PWA with local-only encrypted data storage.

## Included
- PIN unlock (4–8 digits), PBKDF2 key derivation and AES-GCM encrypted planner vault
- Dashboard, vision board, goals, habits, tasks, monthly planner, progress report
- Gratitude, journal, resolutions, reading/learning, health/fitness, notes
- SBI PO Prelims/Mains syllabus checklist, daily study targets, mock tracker and mistake notebook
- Encrypted backup export/import
- Installable PWA shell

## Deploy with GitHub Pages
1. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root.
2. In GitHub, open **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then Save.
5. Open the published Pages URL in Chrome on your Android phone.
6. In Chrome menu, choose **Add to Home screen** or **Install app**.

## Privacy and important notes
- Planner entries and PIN verifier are stored in browser localStorage on this device; the repository contains only app code.
- The planner vault is encrypted with AES-GCM using a key derived from the PIN. A forgotten PIN cannot be reset to recover the encrypted data; restore from a backup only if you know the PIN used for that backup.
- Export a backup regularly and store it somewhere private. Clearing site data or uninstalling the browser may remove local data.
- GitHub Pages hosts the app code publicly if the repository is public; it does not receive your planner entries.
- This is a personal browser app, not a professionally audited security product. Keep your phone locked and do not share your PIN.
- Use the official SBI notification for final syllabus and exam pattern confirmation; checklist topics are a preparation framework, not an official notification.
