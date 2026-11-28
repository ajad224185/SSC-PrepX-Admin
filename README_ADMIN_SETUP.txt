SSC PrepX — Separate Admin Website

FILES
- index.html: existing Admin Dashboard (moved from ssc-prepx-admin.html)
- login.html: separate Firebase email/password Admin Login
- fiesta-admin-panel.html: Fiesta admin iframe; old hardcoded secondary password removed
- js/firebase.js: same Firebase project configuration as the Student Website
- api/: existing Vercel serverless API endpoints used by the Admin Panel

DEPLOY
1. Create a NEW private GitHub repository named SSC-PrepX-Admin.
2. Upload the contents of this folder to the repository root (not the containing folder).
3. Import this new repository into Vercel and deploy it as a separate project.
4. In Admin Vercel Environment Variables, configure the values required by the copied API code: FIREBASE_SERVICE_ACCOUNT, FIREBASE_SERVICE_ACCOUNT_JSON, GITHUB_TOKEN, GITHUB_OWNER=ajad224185, GITHUB_REPO=SSC-PrepX-Website-, GITHUB_BRANCH=main, STUDENT_SITE_URL=https://sscprepx20.vercel.app, RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET, RAZORPAY_WEBHOOK_SECRET, SUPPORT_BOT_TOKEN, SUPPORT_CHAT_ID. Only configure payment/support variables if you intend to use those API endpoints from this Admin deployment. Never paste secret values into HTML or GitHub.
5. Ensure Firebase Authentication Email/Password provider is enabled.
6. The admin account must already exist in Firebase Authentication and its matching Firestore document users/{uid} must have role: "admin".
7. Update Firebase Authorized Domains to include the new Admin Vercel domain.
8. Review and deploy Firestore/Storage/Realtime Database Security Rules so only users with role == "admin" can read/write admin data. Client-side role checks alone are not a security boundary.

IMPORTANT
- This project uses the same Firebase project/database as the Student Website.
- Existing Student Website remains hosted separately. The Admin Dashboard continues to read course HTML files from https://sscprepx20.vercel.app/course-html/.
- API endpoints are copied, but their environment variables must be configured in the new Vercel project.
- The current ZIP did not include Firestore Security Rules, so their protection has NOT been verified or changed.
- APK install analytics is not yet wired to Android. It requires an update to the Android app to create a stable per-install ID and send first-open/open/session events.
- Build the separate Admin APK after the Admin Vercel URL is deployed; use that URL in the Admin APK WebView.
