# Lumi AI
Aplikasi chat AI (Capacitor/Android). Tidak ada server sendiri: app memanggil API penyedia AI langsung.

1. Upload semua file ke repo GitHub baru (branch `main`).
2. Repo > Settings > Secrets and variables > Actions > New secret:
   - `GEMINI_API_KEY` = key dari aistudio.google.com (default, model `gemini-3.7-flash`)
   - `DEEPSEEK_API_KEY` = opsional
3. Tab Actions > Build APK > Run workflow, unduh APK di Artifacts.

Key juga bisa diisi langsung di app (Pengaturan). Model bisa diganti di Pengaturan
(saran: gemini-3.7-flash, gemini-3.8-flash, gemini-flash-latest).
