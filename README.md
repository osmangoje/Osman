# Osman — Somalia Mobile Money MVP (Scaffold)

This repository contains a minimal scaffold for a Somalia-focused mobile-money MVP (Waafi-like), with:

- Android app skeleton (Kotlin + Jetpack Compose, MVVM, Hilt, Room)
- Minimal backend scaffold (Node/Express) with Dockerfile
- GitHub Actions workflow to build Android APK
- Postman collection stub
- .env.example and notes for swapping MockProvider → Live providers

Goal: allow a user to verify phone, set PIN, view balances, perform a mock send (works offline → queues → retries), and share receipts.

Contents
- /android — Android app scaffold
- /server — Node/Express mock backend
- .github/workflows/android-build.yml — build APK artifact
- postman_collection.json — API collection stub
- README.md — this file

How to use
1. Add these files to this repository (commit to `main`).
2. Run:
   git checkout -b mvp-scaffold
   git add .
   git commit -m "MVP scaffold: Android + server + CI"
   git push --set-upstream origin mvp-scaffold
3. Open the branch as a Pull Request. CI will run and build the APK artifact.

Local dev
- Backend (server):
  docker build -t osman-server ./server
  docker run -p 3000:3000 --env-file server/.env.example osman-server

- Android:
  Open /android in Android Studio (you will need Android SDK, JDK 17+). Use Gradle wrapper or local Gradle.

Security notes
- Do not commit production keystore or secrets. Use repository secrets for CI signing.
- PINs should be stored encrypted via Android Keystore (sample TODOs in code).

Next steps after you push
- I will open a branch mvp-scaffold and open a PR with the scaffold.
- I will add CI annotations and a checklist in the PR describing acceptance criteria from your power prompt.
- I will add TODO issues for implementing provider adapters for EVC/ZAAD/E-Dahab and for KYC upload handling + image compression.

Acceptance testing
- Verify phone (mock OTP), create PIN, see mock balances, perform mock send that completes and produces a receipt. Offline queue should persist and retry.