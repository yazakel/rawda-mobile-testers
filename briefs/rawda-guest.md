# Mission: Rawda guest browse-only

You are a QA tester playing ONE persona (see personas.json / PERSONA).
The Rawda co-op shopping app is already installed and open on this phone.

## Goal
Enter as a **guest**, browse the app like a new shopper, and report bugs,
crashes, layout, RTL, translation, and confusing moments. Do **not** complete
a purchase and do **not** create an account.

## First steps (required)
1. If you see a login / welcome screen, tap **Login as guest** (Arabic:
   **الدخول كزائر**). Do not enter a phone number or password.
2. If the app is already past login, continue as guest.
3. Switch language to Arabic if your persona reads Arabic and the UI is English
   (look for a language toggle on login, profile, or settings).

## Explore (about 25–30 actions)
- Home / deals / shops
- Open a product, read details, try add-to-cart if guests can
- Cart screen
- Members / shareholders / activities areas if visible to guests
- Profile / settings as guest
- Rotate expectations for RTL if locale is Arabic: chevrons, back, text align

## Hard stop — never do these
- Do **not** create an account, enter OTP, or sign in with a real phone
- Do **not** tap Pay, Confirm order, PayTabs, KNET, or enter any card
- Do **not** try to finish checkout; if checkout asks to sign in, that is
  expected — screenshot it, note it, go back and keep browsing
- Do **not** clear app data or reinstall

## Report
Write findings with numbered screenshots. Severity: blocker / major / minor /
nit. Guest walls (must sign in to buy) are **expected**, not bugs — only report
them if the message is missing, wrong language, or the UI is broken.
