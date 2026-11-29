# AR brand notes: the "Tuned" family

Reference for anyone (Alireza, Claude, Codex) building or publishing an AR project.
Follow this so every app and every page looks and sounds like one family.

## Maker
- **Brand:** AR (Alireza Rajabi)
- **Sign-off (always visible on the main screen, not only in About):** `Made with ❤ by Alireza Rajabi`
- **Contact:** support@bizkonic.com
- **Website:** https://alirezarajabi.com (Netlify, with DNS at GoDaddy. Never change DNS for a new project.)

## The family
| App | Tagline | Main color | Status |
|---|---|---|---|
| **PC Tuned** | Keep your PC in tune | Forest `#2E6B57` | v5.5, live at /pc-tuned/ |
| **Net Tuned** | Find out what's wrong with your internet | Lagoon `#0E7C86` | in progress |
| **Print Tuned** | (printer helper) | Copper `#A8703F` | planned |

Each app has its own main color so it is recognised at a glance, and shares everything else.

## Colors (from alirezarajabi.com)
- Deep forest `#142C2B` for dark backgrounds, splash screen
- Cream `#F7F4EE` for light backgrounds, text on dark
- Copper `#DDA77D` for highlights, thin frames, progress bars
- Status: OK `#3DDC97`, Warning `#FFB547`, Problem `#FF6B6B` (auto-adjusted for contrast)
- Every text color must pass WCAG 4.5:1 contrast (apps use a built-in contrast engine)

## Fonts
- **Website pages:** Cormorant Garamond (headings, with italic key words) + Manrope (body)
- **Apps:** Ink Free / Segoe Print for titles, menu and big numbers (friendly); Segoe UI for body text

## Look & feel
- Website: minimal, editorial; a small UPPERCASE label, then a big heading with an *italic* word, then short text
- Apps: left sidebar with the AR logo in a slowly rotating gradient frame; robot mascot (blinks, winks, shows a mood)
- Light / Dark switch + 8 color dots at the bottom-left of every app
- Something must always move while the app works (splash with moving bar, spinning ring, flowing dots). Never a frozen screen.

## Voice
- The app speaks for itself: "Good morning, Sara 👋", with the name read from Windows. Never "I'm Alireza".
- Plain English, short sentences, no jargon. Say what happened and what to do.
- Never claim a speed-up without measuring it.

## Safety rules (all apps)
- Works locally. No telemetry, no ads, no accounts.
- Never touch personal files, passwords, cookies or logins.
- Never disable Defender, Firewall, BitLocker, Windows Update or Recovery.
- Every change that alters a setting can be undone.
- Ask before anything that disconnects the user or needs a restart.

## Shipping
- App: PowerShell 5.1 + WPF; installer = Go `.exe` (requireAdministrator, robot icon)
- Also a **Portable** folder for USB: `Start <App>.bat` (installs nothing) + `Install on this PC.exe`
- GitHub: one public showcase repo per app (README, screenshots, `download/`), all-rights-reserved LICENSE;
  commits use the private noreply email
- Website: Codex adds each app at `alirezarajabi.com/<app-name>/` **the same way as AR English**,
  plus a card in the projects section and full SEO (title, description, Open Graph, JSON-LD
  SoftwareApplication, sitemap). Then request indexing in Google Search Console.
- Screenshots: never publish personal file paths (e.g. skip "Big Files").
