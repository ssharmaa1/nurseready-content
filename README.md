# NurseReady NCLEX Prep — Content

This repo hosts the public website for the **NurseReady NCLEX Prep** app: the
privacy policy and terms of use required for App Store Connect / Play Console
listings, plus a small landing page.

## Structure

```
docs/
  index.html    ← GitHub Pages landing page
  privacy.html  ← Privacy Policy (mirrors lib/presentation/screens/legal/privacy_policy_screen.dart)
  terms.html    ← Terms of Use (mirrors lib/presentation/screens/legal/terms_screen.dart)
```

The in-app legal screens are the source of truth — if you edit the policy
text in the Flutter app, update these HTML pages to match.

## GitHub Pages

Live at: `https://ssharmaa1.github.io/nurseready-content/`

To enable: **Settings → Pages → Source → Deploy from branch → main → /docs**

## Remote question content (not yet set up)

`nclex-prep`'s `RemoteContentService` is wired to fetch
`data/content_version.json` and `data/questions.json` from this repo's `main`
branch to push question updates without an app store release. That `data/`
folder doesn't exist yet — add it (see `ozready-content/data/` for the
sibling app's format) when remote content sync is needed. Until then the sync
call 404s silently and the app just uses its bundled question bank.
