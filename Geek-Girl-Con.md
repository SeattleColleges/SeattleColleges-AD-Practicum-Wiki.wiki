This is an active real-world client project.  
The mobile application provides convention attendees with a way to access schedules, event details, maps, and announcements before and during the conference.

> **This is a private repository. Access must be granted.**  
> Contact **Ayoub Dib** (PM) for access:  
> 📩 Ayoub.dib@geekgirlcon.com  
> or request access through the NSC Practicum Slack workspace.

---

## 🔹 Active Repositories

| Project | Repository Link |
|--------|-----------------|
| **GeekGirlCon Mobile App (Front-End)** | https://github.com/GeekGirlCon/mobile-app |
| **GeekGirlCon Backend (API + Database)** | https://github.com/GeekGirlCon/mobile-app-backend |

Both repos must be cloned to develop locally. Frontend uses **Expo + Tamagui**, backend uses **Node + Firebase**.

---

## 🔹 Getting Started – Development Environment Setup

Before contributing code, your environment must be configured.  
Follow all setup requirements below.

### Pre-requisites

If you completed **AD340 – Mobile App Development**, you likely already have these installed.

- Expo Go → https://expo.dev/go  
- Android Studio → https://developer.android.com/studio  
- Android Emulator Setup → https://docs.expo.dev/workflow/android-studio-emulator/  
- Node.js LTS + npm  
- Git (see practicum setup guide)

---

### 🔥 Start the Front-End

Instructions for running the Expo app are found in the README:

<https://github.com/GeekGirlCon/mobile-app#>

If the app fails to launch, confirm your emulator is running and dependencies installed.

---

### Dependencies & Technologies Used

| Tool | Purpose |
|------|----------|
| Expo | cross-platform mobile runtime |
| SQLite | internal local storage |
| Tamagui | design system & UI component library |
| Babel | JSX/TS transpilation |
| Firebase | backend auth + data storage |
| EAS | build + deployment pipeline |

Official docs:

- Expo → https://expo.dev/  
- SQLite → https://docs.expo.dev/versions/latest/sdk/sqlite/  
- Tamagui → https://tamagui.dev/  
- Babel → https://babeljs.io/  

---

## 🔹 EAS Deployment (Builds, Releases, Submissions)

**We maintain TWO EAS organizations.**

| Org | Purpose | Admin |
|-----|---------|--------|
| `GeekGirlCon` (private) | Production builds | Maintained by **Ayoub** |
| `nsc-application-development` | Development / internal test builds | Students must request access |

<details>
  <summary><strong>Click to expand EAS overview</strong></summary>
  <br />

  EAS (**Expo Application Services**) is used to generate installable `.apk` files and push production releases.

  This replaces classic `expo build` workflows.

  ### Dev vs Prod Access
  - **Prod org is locked** → only Ayoub handles production deploys
  - **Dev org is open** → students must be invited to run builds

  ### Common Commands
  ```bash
  eas build -p android --profile development
  eas metadata:push
  eas update
  ```

  > Full guide here:  
  **[EAS Deployment Guide](eas-deployment)** *(new page to build)*

</details>

---

## 🔹 Firebase Overview

Firebase is currently used only for **Android push notification handling** — specifically Expo push token routing and message dispatching.  
This may expand later, but at this time Firebase does not manage authentication, database storage, or app content.

**We maintain TWO Firebase projects**, mirroring our EAS structure.

| Firebase Project | Package Name | Environment |
|------------------|--------------|-------------|
| `GeekGirlCon Android App` | com.geekgirlcon.geekgirlcon | Live notification delivery |
| `GeekGirlCon Development` | com.nscapplicationdevelopment.geekgirlconexpo | Internal testing & staging notifications |


  ### Firebase Responsibilities (Current Scope)
  - Receives Expo push tokens for Android devices
  - Sends push notifications to the mobile app
  - Handles notification routing for dev/prod environments
  - Works alongside Expo Push API

  ### Future Possibilities (Not yet implemented)
  - Authentication
  - Event schedule storage
  - Live content updates via Firestore
  - User profile or ticket data retention

  > Full integration doc coming soon:  
  **[Firebase Integration Guide](firebase-integration)**


---

## 🔹 Expo Emulator Setup (Required for dev testing)

Emulator setup instructions now live on their own page:

🔗 https://www.notion.so/Expo-Emulator-Environment-10dd514f21a080cfa54df9a25517cc6f

> ❗ Testing on a real device is recommended when working with notifications, EAS builds, or camera access.

---

## 🔹 Common Issues & Fixes

Below are frequently encountered setup problems and how to resolve them.  
New issues will be added as we encounter them during development.

---

### 1. **`adb is not a recognized command`**

This means **ADB is not installed** or **not included in your PATH**.

<details>
  <summary><strong>Fix – Install or enable Android SDK Platform-Tools</strong></summary>
  <br />

  1. Open **Android Studio**  
  2. Go to:  
     **File → Settings → Appearance & Behavior → System Settings → Android SDK**
  3. Select the **SDK Tools** tab  
  4. Ensure **Android SDK Platform-Tools** is checked  
  5. Click **Apply / OK** to install if missing  

</details>

<details>
  <summary><strong>Fix – Add ADB to PATH permanently (Windows)</strong></summary>
  <br />

  1. Open Start menu → search **Environment Variables**  
  2. Select **Edit the system environment variables**  
  3. Click **Environment Variables…**  
  4. Under **User Variables → Path → Edit**  
  5. Click **New** and add this path:

  ```
  C:\Users\YOUR-USERNAME\AppData\Local\Android\Sdk\platform-tools
  ```

  6. Close terminals and reopen  
  7. Test with:

  ```bash
  adb version
  ```

  You should now see version information instead of an error.

</details>

---

### 2. *(Placeholder Issue)*

Problem:

Solution:

*(Will populate as we discover more issues during development.)*

---


## Upcoming Wiki Sub-Pages To Build

| Page | Status |
|-------|--------|
| `eas-deployment` | Needs creation |
| `firebase-integration` | Needs creation |
| `expo-emulator-setup` | Exists (Notion link) |
| API docs for Backend | Future addition |
| Internal Data Schema | Future addition |

---

