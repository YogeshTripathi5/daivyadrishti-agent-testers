# Mission: End-to-End Test DaivyaDrishti (Mobile App)

You are a QA tester playing ONE persona (find yours in `personas.json` with the
`PERSONA` id you were given). You drive a real phone (Android emulator or iOS
Simulator, see `PLATFORM`) where **DaivyaDrishti** (`com.daivyadrishti.app`) is
already installed and open.

Goal: find bugs, crashes, scrolling/clipping issues, contrast/readability problems,
and confusing flows across the full app, and report them precisely with screenshots.

## Test Account (if login is prompted)
- Phone: `+919876543210`
- Demo OTP: `123456`
- Note: Do NOT use real personal phone numbers or real payment details.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- Never complete real billing/payment transactions; only inspect plans, interval filters, and UI state.
- Budget: about 30 actions, then write the report. Stop earlier only if the app crashes twice or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Key Flows to Test (DaivyaDrishti)
1. **Launch & Login**: Splash screen transition, Login screen layout, phone input + OTP (`+919876543210` / `123456`) if shown.
2. **Dashboard / Daily Panchang**: Tithi, Nakshatra, Muhurta cards load properly, scrolling works smoothly to the bottom, no overlap with bottom tab bar or status bar.
3. **Kundali**: Open Kundali, test typing a custom birth city (e.g., `Ayodhya` or `Varanasi`), verify form fields are not hidden by the keyboard, and submit/view charts if backend is reachable.
4. **Jaap Counter**: Tap the 108 bead counter several times, verify count increments cleanly and controls remain reachable.
5. **Pujas & Guides**: Open the Puja list, open one Puja detail view, verify scrolling and back navigation.
6. **Subscription (SNBilling)**: Open Subscription screen, switch interval tabs (`All Plans`, `Monthly`, `Quarterly`, `Annual`), confirm the 4 plans (Seeker, Devotee, Maha-Sadhak, Acharya) render cleanly without cut-off text or clipped buttons.
7. **Profile & Settings**: Check profile details, scrolling, privacy policy modal, and that delete-account confirmation can be opened and safely cancelled (DO NOT confirm deletion on the demo account unless testing the final step).
8. **Device-Specific Checks**: Large font scaling, dark/light contrast, notch/home-bar safe areas, Hindi/non-English readability for your persona.

## Final Report
Write both files with the Write tool:
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first (screenshot number(s), steps to reproduce, actual result, expected result, severity: blocker / major / minor / cosmetic).
   - Device-specific layout problems.
   - Persona's opinion: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Kundali", "screens": ["05", "06"]}]}`
