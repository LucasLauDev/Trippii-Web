# Trippii Legal & Trust Center

Official public web pages for **Trippii** (Sarawak tourism & itinerary planning Flutter mobile app), hosted on GitHub Pages at **`https://trippii.myitscm.com`** with clean URLs (no `.html` extension).

## Clean URLs for Third-Party OAuth Verification

| Purpose | URL |
| :--- | :--- |
| **App Homepage** | `https://trippii.myitscm.com` |
| **Privacy Policy** | `https://trippii.myitscm.com/privacy-policy` |
| **Terms of Service** | `https://trippii.myitscm.com/terms-of-service` |
| **User Data Deletion (Facebook / Google Play)** | `https://trippii.myitscm.com/data-deletion` |

## GitHub Pages & Custom Domain Setup

This repository includes a GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) that automatically publishes the site to GitHub Pages on every push to `master`.

1. **Push to GitHub** (`master` branch).
2. **Configure DNS** for `myitscm.com` at your DNS provider:
   - Add a `CNAME` record:
     - **Host / Name:** `trippii`
     - **Target / Value:** `lucaslaudev.github.io`
3. **Enable GitHub Pages via GitHub Actions** in `LucasLauDev/Trippii-Web`:
   - Go to **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, select **GitHub Actions**.
   - Under **Custom domain**, enter `trippii.myitscm.com` and click **Save** (also kept in the `CNAME` file).
   - Once DNS resolves, check **Enforce HTTPS**.
   - Trigger or wait for the **Deploy to GitHub Pages** workflow in the **Actions** tab to complete.

## Where to Paste These URLs

- **Google Cloud Console (OAuth Consent Screen):**
  - Application home page: `https://trippii.myitscm.com`
  - Application privacy policy link: `https://trippii.myitscm.com/privacy-policy`
  - Application terms of service link: `https://trippii.myitscm.com/terms-of-service`
  - Authorized domain: `myitscm.com`
- **Meta for Developers (Facebook Login → App Settings → Basic):**
  - Privacy Policy URL: `https://trippii.myitscm.com/privacy-policy`
  - Terms of Service URL: `https://trippii.myitscm.com/terms-of-service`
  - User Data Deletion → Data Deletion Instructions URL: `https://trippii.myitscm.com/data-deletion`
- **Microsoft Entra ID (App Registration → Branding & properties):**
  - Home page URL: `https://trippii.myitscm.com`
  - Terms of service URL: `https://trippii.myitscm.com/terms-of-service`
  - Privacy statement URL: `https://trippii.myitscm.com/privacy-policy`
