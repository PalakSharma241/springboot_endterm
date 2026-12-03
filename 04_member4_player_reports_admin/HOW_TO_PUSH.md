# Member 4 — Separate Player View, Reconnect UI, CSV Reports & Admin Console

- **Branch Name:** `member4-player-reports-admin`
- **Owned Files:**
  - `backend/src/main/java/com/quizlive/report/**`
  - `backend/src/main/java/com/quizlive/admin/**`
  - `backend/src/test/java/com/quizlive/LiveQuizArenaIntegrationTest.java`
  - `frontend/src/features/player/**`
  - `frontend/src/features/report/**`
  - `frontend/src/features/admin/**`
  - `frontend/src/features/member4Routes.tsx`

## How to Push Your Branch

```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <repo-folder>
git checkout -b member4-player-reports-admin

# Ab is folder (04_member4_player_reports_admin) ke andar ke 'backend' aur 'frontend' folders
# ko repo ke root me copy-paste karo (overwrite/merge folders).

git status
git add backend frontend
git commit -m "feat(member4): separate player view, reconnect restore, CSV report & admin console"
git push -u origin member4-player-reports-admin
```

Phir GitHub par `member4-player-reports-admin` -> `main` ka Pull Request open karo.
