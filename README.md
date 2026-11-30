Official Veil desktop app releases.
# Veil Assist

<div align="center">

<img src="assets/veil-assist-cover.jpg" width="100%" alt="Veil Assist" />

<h1>Veil Assist</h1>

### Stay present. Veil keeps up.

A privacy-aware floating desktop assistant for calls, presentations, and focused work.

[Website](https://veil-assist.punkuzshah.com.np) · [Releases](https://github.com/punkuz/veil-releases) · [Report an Issue](https://github.com/punkuz/veil-assist/issues)

</div>

---


## ✨ See Veil Assist in Action

<div align="center">

<img src="assets/veil-live-session.jpg" width="75%" alt="Veil Assist live session" />

</div>

Veil Assist brings real-time transcription, contextual AI answers, and session notes into a floating desktop experience.


## 🏗️ Architecture Overview

Veil Assist combines an Electron desktop application, Supabase-backed authentication and session management, realtime transcription, AI-powered answer generation, and local session storage.

```mermaid
flowchart TB
    USER["User"]

    subgraph APP["Electron Desktop Application"]
        UI["Floating Interface"]
        SESSION["Session Manager"]
        CAPTURE["Screen & Audio Capture"]
        CONTEXT["Context & Question Processing"]
        STORAGE["Local Session Storage"]
        SECURE["Electron safeStorage"]
    end

    subgraph BACKEND["Supabase"]
        AUTH["Supabase Auth"]
        DB["Profiles & Credits"]
        ADMIN["Role-Protected Admin Functions"]
    end

    subgraph AI["AI Providers"]
        TRANSCRIBE["Realtime Transcription"]
        ANSWER["AI Answer Generation"]
        GEMINI["Gemini"]
        OPENAI["OpenAI"]
        CUSTOM["Custom OpenAI-Compatible APIs"]
    end

    USER --> UI
    UI --> SESSION
    SESSION --> CAPTURE
    CAPTURE --> CONTEXT

    UI --> AUTH
    AUTH --> DB
    DB --> ADMIN

    CONTEXT --> TRANSCRIBE
    TRANSCRIBE --> CONTEXT
    CONTEXT --> ANSWER

    ANSWER --> GEMINI
    ANSWER --> OPENAI
    ANSWER --> CUSTOM

    CONTEXT --> STORAGE
    SESSION --> STORAGE
    SECURE --> STORAGE
```

### Core Components

- **Electron:** Desktop interface, floating overlay, keyboard controls and session lifecycle.
- **Supabase:** Authentication, user profiles, role management, session credits and usage records.
- **Session Processing:** Screen context, audio transcription and question detection.
- **AI Providers:** Gemini, OpenAI and custom OpenAI-compatible providers.
- **Local Storage:** Session recordings, transcripts, notes and answer history.
- **Secure Storage:** Encrypts AI provider keys and Supabase session tokens using Electron safeStorage.

---

---
Current version: **0.7.0-beta.18**

## Run locally

Authentication must be configured before the app unlocks. Complete the Supabase setup below first, then run:

```bash
npm install
npm start
```

## Set up authentication

Veil uses Supabase Auth for mandatory email/password authentication. The sign-up, sign-in, password-reset, session-refresh, and sign-out requests run in the Electron main process; the renderer never receives the Supabase publishable key or the saved refresh token.

1. Create a Supabase project and open its API settings.
2. Copy `auth-config.example.json` to `auth-config.json`, then add the **Project URL** and **Publishable key**. Never put a `service_role` or secret key in this desktop app. The real config file is ignored by Git.
3. In Supabase **Authentication → URL Configuration**, add `veil-assist://auth/callback` to the allowed redirect URLs.
4. Keep email/password authentication enabled and turn **Confirm email** off. Veil's demo signup flow creates the account and signs the user in immediately; if confirmation remains enabled, Supabase will send a confirmation email and cannot return an immediate session.
5. Open Supabase **SQL Editor** and run [`supabase/session_credits.sql`](supabase/session_credits.sql). This creates protected user profiles, the default `user` role, three trial sessions, credit balances, usage records, atomic credit-deduction functions, and role-protected admin functions. The script is safe to rerun when upgrading an existing project.
6. Restart Veil. The app remains locked until a valid account signs in.

Example configuration:

```json
{
  "supabaseUrl": "https://YOUR_PROJECT.supabase.co",
  "supabasePublishableKey": "YOUR_PUBLISHABLE_KEY",
  "redirectUrl": "veil-assist://auth/callback"
}
```

Password recovery still uses email and opens the packaged app through the registered `veil-assist://` link to display the new-password form. Test recovery from the packaged build because custom-protocol behavior is operating-system controlled.

Every new account receives the `user` role. To make your own account an administrator, change only that account from the Supabase SQL Editor:

```sql
update public.profiles
set role = 'admin', updated_at = now()
where user_id = (select id from auth.users where email = 'you@example.com');
```

In Supabase, open **Table Editor → public → profiles** to see each user's `role`, `paid_credits`, and `trial_sessions_remaining`. The Authentication users screen only shows login accounts; these app-specific fields live in `public.profiles`.

An `admin` role has unlimited session time and never consumes trials or credits. Admins receive an additional **Admin** tab that searches accounts by email or user ID, then shows matching profile and session-usage information with controls to add or remove paid credits. The tab never loads the complete user list by default. The database functions verify the caller's admin role for every request; hiding the tab is not the security boundary. Do not put a Supabase `service_role` key in the app.

Run the latest SQL file before using the Admin tab. Administrators can then grant purchased credits inside the app. The equivalent dashboard operation for two 30-minute credits is:

```sql
update public.profiles
set paid_credits = paid_credits + 2, updated_at = now()
where user_id = (select id from auth.users where email = 'customer@example.com');
```

Public sign-up allows anyone to create a demo account while **Confirm email** is disabled. For invitation-only or domain-restricted access, enforce that policy in Supabase; hiding the sign-up button in a desktop client is not a security boundary.

Official references: [Supabase email/password sign-up](https://supabase.com/docs/reference/javascript/auth-signup), [password recovery](https://supabase.com/docs/reference/javascript/auth-resetpasswordforemail), and [redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls).

## Set up AI answers

Gemini is the default and easiest testing option:

1. Create your own key at [Google AI Studio](https://aistudio.google.com/apikey).
2. Open **Settings** in Veil and select **Gemini · free tier available**.
3. Paste the key, press **Save**, and leave the preset endpoints/models unchanged.
4. Open **Session**, keep **Live transcript**, **Auto-answer questions**, and **Monitor screen questions** enabled, confirm consent, then start the session.

The Gemini preset uses the latency-oriented `gemini-3.5-flash-lite` model for answers and `gemini-3.5-transcribe-live` for realtime speech-to-text. Google documents free-tier availability and rate limits for these models. Free-tier content may be used by Google to improve its products; use a paid tier if that data treatment is unsuitable.

Official references: [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing), [Gemini live transcription](https://ai.google.dev/gemini-api/docs/live-api/live-transcribe), and [Gemini OpenAI compatibility](https://ai.google.dev/gemini-api/docs/openai/).

OpenAI is also available from the provider menu. It uses `gpt-6.1-terra` for answers and `gpt-live-transcribe` for realtime speech-to-text. OpenAI API billing is separate from a ChatGPT subscription. Custom providers use the configured OpenAI-compatible chat and file-transcription endpoints.

Official reference: [OpenAI realtime transcription](https://developers.openai.com/api/docs/guides/realtime-transcription).

The AI API key and Supabase session tokens are encrypted with Electron's `safeStorage` API before they are written to disk. Passwords are sent directly to Supabase over HTTPS and are never stored by Veil.

Each authenticated account has an isolated local workspace. Answer history uses a user-specific browser-storage key; AI settings and the encrypted provider key are stored in a profile keyed by the Supabase user ID. Session files are written beneath the storage folder selected in Settings, inside separate user and session subfolders. Switching accounts clears the previous workspace from renderer memory before the next profile is loaded. Data created by pre-authentication versions remains unassigned and is no longer loaded into authenticated accounts.

## Keyboard controls

| Shortcut | Action |
| --- | --- |
| `Cmd/Ctrl + Shift + Space` | Show or hide the overlay |
| `Cmd/Ctrl + Shift + Enter` | Show the overlay and focus the prompt |
| `Cmd/Ctrl + Shift + T` | Toggle the browser visibility-test banner |
| `Cmd/Ctrl + Option/Alt + Arrow` | Move the overlay left, right, up, or down |
| `Cmd/Ctrl + Enter` | Send the current question |

The eye button in the title bar controls screen-share visibility independently from minimizing the app:

- A glowing sky-blue eye with a slash means Veil requests exclusion from screen sharing.
- A normal, unglowed eye means Veil is allowed to appear in screen sharing.
- The minus button hides Veil locally without changing screen-share protection.

Veil has no macOS Dock or menu-bar icon. Use `Cmd/Ctrl + Shift + Space` to show it again after hiding it.

The **Launch at login** setting is available from an installed packaged build. It is disabled during `npm start` development launches because macOS does not permit the development Electron executable to register Veil as a login item.

## Meeting sessions

New users receive three separate 10-minute trial sessions. Before starting, a normal user chooses whether to use an available trial or one purchased credit for a 30-minute block. Credit balances refresh when the Session tab opens, through the manual **Refresh** button, and once more before a session starts. The active-session header shows the selected block and a countdown that decreases every second. One minute before a block ends, Veil shows an eight-second notice. Trial sessions cannot be extended and stop when their timer reaches zero. A paid session automatically uses one more full credit for another 30 minutes when a credit is available; otherwise it stops. The user can stop before extension to avoid using another credit. Once extended, the whole credit is deducted even if the user stops seconds later. Administrators have unlimited session time, so Veil hides the credit selector and balance-refresh control for them. Balances and deductions are handled atomically in Supabase rather than editable local storage.

Each session can have its own instructions or job description and a local PDF, DOCX, TXT, or Markdown resume. Veil extracts and bounds that context locally, so starting capture does not wait for a separate AI summarization request. The selected answer model receives the bounded session context with each relevant question. When session instructions or a resume are present, they replace the global **Assistant instructions** from Settings for that session; the global instructions are used only when no session-specific context was supplied. Detailed coding answers can include the approach, implementation, complexity, and edge cases when requested. Veil does not upload the original resume to application storage; it keeps a local copy inside that session’s folder. Extracted resume text is sent to the user-selected AI provider only as answer context because that provider must analyze it to answer questions.

The **History** tab lists up to 100 locally saved sessions inside the app. Opening one session hides the other cards and expands that session across the full available panel; collapse it to return to the list. File actions sit in a compact toolbar at the top. A full-width viewer provides aligned **Instructions**, **AI Notes**, and **Transcript** tabs, showing only the sections available for that session. Long content scrolls inside the selected pane. **Delete session** asks for confirmation and moves the complete local session folder to the operating system Trash so it can be recovered.

1. Open the **Session** tab and give the session an optional name.
2. Choose microphone, system audio, live transcription, automatic spoken-question answers, and screen-question monitoring. AI features require a saved API key.
3. Move the pointer onto the display you want to capture. Veil automatically chooses the display nearest the pointer.
4. Confirm that everyone who needs to consent has consented, then press **Start session**.
5. On macOS, grant Screen & System Audio Recording and Microphone access when prompted. On Windows, allow microphone access and permit desktop apps in **Settings → Privacy & security → Microphone**.
6. Check the live badges: they report whether screen, microphone, and system audio are actually available.
7. Speak a test question such as “What are the three next steps?” The finalized transcript should appear, followed by a **Suggested answer** card.
8. Put a clear question in a meeting chat, slide, or document on the shared display. Veil checks changed frames periodically. Use **Scan screen** for an immediate manual check if automatic detection misses it.
9. Drag the small horizontal handle above **Suggested answer** to give the answer more or less room. Double-click the handle to reset its height.
10. Use **Hide preview** when you do not need the captured-screen preview. Capture and screen monitoring continue while the preview is collapsed.
11. Keep the red **Recording** indicator visible while recording. It remains in the title bar when you change tabs. Press **Stop session** to finish and safely close the file.

The default storage folder is `~/Movies/Veil Sessions` on macOS and `Videos\Veil Sessions` on Windows, and it can be changed in Settings. Choosing a folder validates and saves it immediately; History refresh scans that persisted folder and reports the exact location used. Veil creates a folder for the signed-in user and then one timestamped folder per session. Each session folder contains `recording.webm`, `session.txt` with the transcript, AI notes, and Q&A, and `notes.txt`. The preview is muted to avoid audio feedback; the saved recording includes the enabled audio tracks that the operating system made available.

During a session, Veil refreshes a compressed visual-context frame approximately every three seconds and streams enabled meeting audio to the selected realtime transcription service. When a finalized utterance looks like a question or interview prompt, Veil sends the detected request, a bounded recent transcript, bounded session context, and the latest compressed screen frame to the selected answer model. Failed automatic answers are retried once and queued spoken questions are not marked answered until a response succeeds. When **Monitor screen questions** is enabled, it also checks a changed frame about every 20 seconds for a new written question. You can trigger the same check immediately with **Scan screen** or ask manually from the **Answer** tab. The complete video recording is not uploaded by the session recorder.

Every successful manual, spoken, or screen-detected answer is added to **Answer history** instead of replacing the previous result. History reads from oldest at the top to newest at the bottom, like a normal chat, and automatically scrolls to the latest answer. Up to 100 entries are stored locally in the app's browser storage and remain after restart; use **Clear history** to erase them.

Question detection is intentionally conservative: it recognizes question marks, common question openings, and conversational requests such as “walk me through…”. It can miss an unclear or incomplete utterance, so manual questions remain available.

For the most reliable macOS permission ownership, test session capture from the packaged app rather than from `npm start`; a development launch can cause macOS to associate permissions with Terminal or Electron.

## Privacy behavior

- Calls `setContentProtection(true)` on the Electron window.
- Uses a frameless, always-on-top accessory window.
- Hides the macOS Dock icon and skips the Windows taskbar.
- Keeps standalone screenshot capture explicit and user initiated; session visual frames begin only after **Start session**.
- Starts screen and audio capture only after an explicit session action and consent confirmation.
- Shows a red recording indicator in the Session view and title bar while a session is active and the overlay is visible.
- Saves meeting recordings locally; live audio is streamed to the configured transcription provider only when live transcription is enabled.
- Sends the latest screen frame and recent transcript to the answer provider for spoken-question answers, manual questions with an attachment, manual screen scans, and changed-frame checks while **Monitor screen questions** is enabled.
- Stores answer history locally. It is not uploaded as a batch or used to train a local model.
- Automatically generates important session notes after a meeting, shows them in the Notes tab, and includes them in the saved session text file.

Use the app only with informed consent and in accordance with workplace, meeting, assessment, and local-law requirements.

## Test browser screen sharing

1. Start Veil Assist and press `Cmd + Shift + T`. A large magenta test banner should be visible locally.
2. In another terminal, run `npm run privacy-test`.
3. Open `http://127.0.0.1:4173` in Chrome, Edge, Safari, or Firefox.
4. Press **Start test** and choose **Entire Screen** in the browser sharing picker.
5. A passing result says the banner was visible locally but absent from that browser's captured stream.
6. Repeat in each browser you plan to use. Finally, join a private Google Meet from a second device/account, share **Entire Screen**, and confirm the overlay is absent on the receiving device.

The automated result is specific to the browser, macOS version, and capture path being tested; it is not a universal guarantee for other capture software.

## Verify and package

```bash
npm run check
npm test
npm run dist:mac
npm run dist:win
```

macOS release distribution requires your own Apple Developer signing and notarization setup.
The Windows command builds an x64 NSIS installer. Public Windows distribution should use an Authenticode code-signing certificate; an unsigned beta may trigger Microsoft Defender SmartScreen warnings. Build any future portable edition from a native Windows CI runner rather than relying on cross-host NSIS packaging.

The generated installers are written to `dist/`. This beta’s artifacts contain `0.7.0-beta.18` in their filenames.

### Windows beta acceptance checklist

Test the installed build on Windows 10 and Windows 11 before wider distribution:

1. Sign up, sign in, password recovery, sign out, and automatic session restoration.
2. Add an AI key, refresh credits, and run trial, paid-credit, extension, expiry, and unlimited-admin sessions.
3. Record an Entire Screen session with microphone and system audio, then verify `recording.webm`, `session.txt`, and `notes.txt`.
4. Verify all global shortcuts, hide/restore behavior, overlay movement, launch at login, and custom session storage.
5. Share the Entire Screen through Google Meet from a second account/device and verify whether Windows capture protection excludes Veil. Repeat for every conferencing app you intend to support.
6. Install and uninstall the NSIS build and check Microsoft Defender/SmartScreen behavior.
