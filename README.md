# दिहाड़ी डायरी · Dihadi Diary

A Hindi voice wage diary and voice-signed work agreement for daily-wage construction workers who can speak but often cannot read.

**Live app:** https://swapnilporwal8.github.io/dihadi-diary-v3/ (open in Chrome; the mic needs HTTPS)

Built for the Scaler x Wispr Flow "India Runs on Voice" hackathon by Swapnil Porwal and Nikhil Porwal.

## The problem

Work on a site is agreed by word of mouth. At the end of the week the contractor pays less, or late, or not at all, and the worker has nothing to show. Since the Labour Codes came into force on 21 Nov 2025 every worker must get an appointment letter and wages on time, but a written letter is of no use to someone who cannot read it.

## Onboarding for people who cannot read

- **Welcome screen** with a picture of the diary, three plain points with icons, a big "सुनें" button that explains the app aloud, and a Hindi / English switch.
- **Role cards** with pictures (worker or contractor), each readable aloud.
- **Sign-up by voice:** a speaker button on every question, a mic on every field (name, mobile number, area), spoken error messages, a 3-step progress bar. No Aadhaar, bank details or photos.
- **PIN** by keypad or spoken.
- **Success screen** with the person's code (read aloud on tap) and the next three steps.
- **Getting-started checklist** inside the app (add contractor and agree the rate, speak today's work, get the first green stamp; for contractors: share code, accept first agreement, confirm first entry), until each is done.
- Example sentences adapt to the person: a new worker sees "add a contractor" first.
- **Home screens** carry an illustrated construction-site banner (worker in a hard hat, contractor with a clipboard look), the amount owed in large type with a button to hear it, and tabs with icons. The mic shows a live waveform while it listens.
- **Work categories:** construction first (shuttering, masonry, plaster, rebar, carpentry, tiles, painting, electrical and plumbing, welding, helper, loading, digging), then other daily-wage work (housework, driving, farm, factory).

## What it does

**For the worker**
- **Voice-signed agreement.** The rate, work, site, hours, pay cycle (daily or weekly) and start date are read out in Hindi. The worker signs by saying "हाँ, मैं सहमत हूँ". The contractor accepts by voice or tap. Both spoken signatures are kept on a printable appointment-letter page with a seal code.
- **Speak the day.** "आज पप्पू के साथ शटरिंग किया, 700 तय था, 300 मिला". The app pulls out the contractor, work, agreed and paid amounts, reads them back, takes corrections by voice ("700 नहीं 650") and saves on "हाँ". If something is missing it asks, then listens again on its own.
- **Check in by voice.** On reaching the site the worker taps or says "काम शुरू"; in the evening "काम ख़त्म". With two contractors the app asks which one, or takes the name from the sentence. Check-ins never add wages: pay comes only from the evening entry and the contractor's confirmation.
- **Optional ID photo.** A face photo, shrunk to 160 px on the phone, so the contractor knows the record is really this worker. Shown only to people he has an agreement with, and on the appointment letter. No Aadhaar or bank photos.
- **Ledger per contractor.** What is owed, days worked, which days the contractor confirmed, and what is overdue under the agreed pay cycle.
- **Labour card.** Days worked in the last 12 months toward the 90 needed to register with the construction workers' welfare board (BOCW Act, section 12), and a work certificate PDF with each contractor's days and their in-app certification.
- **When wages are not paid.** A reminder to the contractor first. Then a complaint letter addressed to the place the worker picks (India Labourline, a labour department claim under section 45 of the Code on Wages, free legal aid through DLSA, or the SAMADHAN portal), with steps for how to submit there. The letter is a real A4 PDF that can be shared on WhatsApp.

**For the contractor**
- **Today's crew.** A roll-call of every worker under agreement: on site (with check-in time), done, or no news, filtered by trade (masonry, shuttering, electrical...). Tap **सुनें** to hear it, or ask "आज कौन काम पर है?" or a worker's name.
- Confirms each day by voice or tap. Confirmed days get a green "पक्की" stamp; a disagreement gets a red "विवाद" stamp with his words kept beside it.
- Records payments, which the worker confirms; a confirmed payment clears the oldest unpaid days first.
- Sees overdue wages before the worker has to complain.
- Certifies a worker's days by voice for the labour card.
- Builds a **fairness score** (paid by the agreed date, answers entries, few disputes, minimum wage or more), which workers see before they sign an agreement.

**Disputes**
When the contractor says "नहीं, 500 दिए थे", the app reads his claim. The worker can accept it, keep his own version, or offer an amount in between; the contractor accepts or refuses the offer. Every settled change is logged with its reason. If it stays unresolved, the complaint letter shows both sides day by day.

## Voice

- Hindi by default, English with one tap (the mic chip in the top bar). Mixed Hinglish works too.
- Number words ("साढ़े छह सौ" = 650, "seven hundred fifty"), "yesterday", "nothing paid", hours that are not rupees ("8 घंटे").
- Codes and phone numbers can be spoken ("पी ए पी यू 42" becomes PAPU42).
- Navigation by voice: "मेरा करार दिखाओ", "नया ठेकेदार जोड़ो", "आज छुट्टी थी", "पैसे नहीं मिले".
- The speech engine's top three guesses are scored and the one the diary can act on is used.
- Checks before saving: a daily wage under 150 ("70 or 700?"), or paid more than agreed, is asked about once.
- Typing and buttons work everywhere voice does.

## How it is built

- **No LLM and no API keys.** A rule-based parser for Devanagari, Roman Hinglish and English, plus a dialogue state machine. It works offline, costs nothing per entry and behaves the same every time.
- **Tamper evidence.** Every change (entry, confirmation, dispute, amendment, deletion) is an event in a SHA-256 hash chain. An edit, insert or delete made outside the app is caught and named. Agreement terms are sealed with their own hash.
- **Pay-date engine** following the Code on Wages: daily-rated wages are due at the end of the shift, weekly-rated before the weekly holiday.
- **Minimum-wage check** against Delhi's notified rates (from 1 Apr 2025); other states are not added yet.
- **Offline-first cloud sync (optional).** Supabase over plain REST, no library. Each phone keeps working without a network. Pushes carry a version check. If two phones changed the same worker's diary, entries are merged one by one and the event log is replayed onto the shared part, so the hash chain stays unbroken.
- **Installable app.** Manifest, icons and a service worker, so it opens full screen and works offline on Android.
- **Single file.** `index.html` holds the whole app (about 290 KB). No build step.

## System check

Tap **System check** on the login screen or the two-phone screen. It runs 99 tests on the real code, on a scratch copy of the data:
off-script Hindi and English sentences, contractor replies, spoken codes and numbers, end-to-end flows (agreement, entry, confirmation, dispute settlement, payments, fairness score, work certificate, complaint letter, check-in and check-out, ID photo), harder off-script answers (no amount yet, "cancel", misheard amounts, denials that start with yes), broken or full phone storage, two-phone sync and merge, and tamper detection. It also checks the device: speech recognition, a Hindi voice, storage and network.

## How it was tested

Besides the in-app System check, every release goes through:
- **90 off-script sentences** (Hindi digits and number words such as सवा, पौने, साढ़े, डेढ़; Hinglish; English; ₹1,200, Rs.700, 700/-) with expected amounts and intents, plus 30 contractor replies ("not correct" and "वो आया ही नहीं" must count as disagreement; "हाँ, कोई दिक्कत नहीं" as yes).
- **Multi-turn conversations**: a note with no amount, corrections, cancelling, nonsense in the middle, a misheard 70 for 700.
- **Two new users from sign-up to complaint letter**: sign-up, code lookup, voice-signed agreement, check-in, entry, confirmation, payment, balance, letter (14 checks).
- **A screen sweep at 320, 360, 390, 768 and 1366 px** of every tab and sheet: no overflow, no "undefined" text, no console errors, touch targets of 44 px.
- **Abuse and failure**: script tags in names and sites (nothing runs), 5 wrong PINs (30 s lock), corrupted or wrong-shaped saved data (opens, keeps a backup), phone storage full (warns, keeps the data in memory), double taps, very long names, an unclosed check-in from an earlier day; about 60 messy inputs through both workers with 0 crashes.

## Try it

Open the live link. On a wide screen you get two phones side by side (worker and contractor) sharing one record. **Mentor guide** lists sentences to try. **Reset demo data** restores the demo.

| Name | Role | Mobile | PIN | Code |
|---|---|---|---|---|
| रमेश | worker | 9876543210 | 1234 | RMSH27 |
| मोहन | worker | 9123456780 | 1234 | MHN38K |
| पप्पू | contractor | 9811122233 | 1111 | PAPU42 |
| राजू | contractor | 9822233344 | 2222 | RAJU17 |
| आशा | worker | 9134567890 | 1234 | ASHA52 |
| सलीम | worker | 9145678901 | 1234 | SALM86 |

All names and data are made up.

**Run locally:** serve the folder over HTTP, for example `python3 -m http.server 8000`, and open http://localhost:8000. The mic works on localhost in Chrome.

## Cloud sync (optional)

So that separate phones share one record:

1. Create a free Supabase project.
2. In its SQL Editor, run once:

```sql
create table public.dihadi_state (
  id text primary key,
  data jsonb not null,
  version bigint not null default 0,
  updated_at timestamptz not null default now()
);
alter table public.dihadi_state enable row level security;
create policy "demo read"   on public.dihadi_state for select using (true);
create policy "demo insert" on public.dihadi_state for insert with check (true);
create policy "demo update" on public.dihadi_state for update using (true);
```

3. In the app, open **Cloud sync** and paste the Project URL and the publishable key (`sb_publishable_...`). Never the secret key; the app refuses it.
4. Other phones join by scanning the QR code on that screen.

These policies are open and meant for demo data only. Real workers' data needs per-user rules first.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Install details (name, icons, colours) |
| `sw.js` | Service worker: offline cache; sync calls always go to the network |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

## Honest limits

- The voice flow has been tested by the team and with automated checks, not yet with workers on a real site.
- Speech recognition uses Chrome's Web Speech API, which needs an internet connection; everything else works offline.
- Minimum-wage rates are Delhi's only.
- A check-in is the worker's own report; it is not GPS-verified.
- The records are confirmed by both sides and tamper-evident, but they are not a legal certificate; the letter says so.
