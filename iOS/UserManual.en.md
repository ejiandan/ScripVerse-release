# ScripVerse User Manual

- Applies to: ScripVerse 1.0.0
- Requires: iOS 15.0 or later
- Language: English (简体中文版本：`UserManual.zh-CN.md`)

---

## 1. What is ScripVerse

ScripVerse is a local-first tool for managing structured information and frequently used text, paired with a custom system keyboard. You can organize your commonly used **Info**, **URLs**, **Scrips**, and **Snippets** into categories, then insert them into the input field of any app with a single tap — no more repetitive copy and paste.

- Design philosophy: built from the smallest details, guided by simplicity; gather every thought, compose with a tap.
- All your data is stored locally on your device and never uploaded to any server.
- Official website: <https://ScripVerse.com/>

---

## 2. Core Concepts

### 2.1 Category

ScripVerse organizes content into four kinds of categories:

| Category | Purpose | Example |
| --- | --- | --- |
| Info | Structured field data | Recipient, address, ZIP, phone, email |
| URL | Frequently used links | Homepage, admin panel, docs |
| Scrip | Templated text with placeholders | Support canned replies, greetings |
| Snippet | Plain text kept for later | Quick notes, drafts to sort out |

Info, URL, and Scrip belong to the **keyboard layer** and are synced to the ScripVerse keyboard. Snippet belongs to the **storage layer**: it stays in the main app and does not appear in the keyboard. Turning on **Show in Keyboard** in the editor and saving converts a Snippet into a Scrip; turning it off moves the Scrip back to Snippets.

You can add, rename, delete, and reorder categories in **Settings → Category Management**.

### 2.2 Entry

Each category contains a number of **entries**. An entry is one group of content (for example, a full set of address fields, one URL, one Scrip, or one Snippet). It has a name so you can find and insert it quickly.

### 2.3 Separator

When creating an **Info** entry, ScripVerse splits a block of text into multiple fields using the **separator** you choose (newline, comma, vertical bar, etc.). Common separators can be managed in **Settings → Separator Management**.

### 2.4 Replacement Value

A **Scrip** entry may contain placeholders (such as `%SCRIP1%`, `%SCRIP2%`). Before inserting a Scrip from the keyboard, you can pick a **replacement value** for each placeholder, and ScripVerse substitutes it automatically on output. Replacement values are managed in **Settings → Replacement Value Management**.

---

## 3. Getting Started

### 3.1 Add Content

1. Tap **Add** at the bottom center of the home screen.
2. Choose a category (Info / URL / Scrip / Snippet).
3. Enter content by category:
   - **Info**: paste or type a block of text and choose a separator to split it into fields.
   - **URL**: enter a URL; if **URL Auto-Processing** is enabled, the title, metadata, and a page snapshot are fetched in the background.
   - **Scrip**: enter templated text and insert placeholders for later substitution.
   - **Snippet**: type or paste plain text; turn on **Show in Keyboard** if you want to use it from the keyboard.
4. Give it a name and save.

> Clipboard quick add: when you open ScripVerse and new text is detected on the clipboard, the Add screen opens automatically with the text prefilled in the Snippet field. iOS asks for your permission before the clipboard is read; if you decline, nothing is read.

### 3.2 Find and Manage

- **Search**: the search box at the top center of the home screen performs full-text search across entry names and content.
- **Filter / Sort**: available at the bottom left and right of the home screen.
- **Edit / Delete**: swipe an entry in the list to edit or delete it.

---

## 4. Enable and Use the ScripVerse Keyboard

Due to iOS security restrictions, the app cannot enable the keyboard for you — you need to turn it on once in system settings.

### 4.1 Enable the Keyboard

1. Open the **Usage Guide** and tap **Open System Settings**.
2. Go to **Keyboards → Keyboards → Add New Keyboard…**.
3. Select **ScripVerse** from the list to add it.
4. To use features such as reading the clipboard, open **ScripVerse** and turn on **Allow Full Access**.

### 4.2 Bring Up and Insert

1. Tap any input field to bring up the keyboard.
2. Long-press the globe icon 🌐 at the bottom-left, or tap it repeatedly, to switch to the **ScripVerse** keyboard.
3. Switch categories along the top, then tap an entry to insert its content at the cursor.
4. For Scrips with placeholders, choose replacement values above the entry first, then tap to output.

### 4.3 Common Keyboard Actions

- **Tap to insert**: tap any entry content to insert it into the target field.
- **Undo / Redo**: undo or redo the most recent tap insertion.
- **Backspace**: tap to delete one character; press and hold for continuous deletion, just like the system keyboard.
- **Font scaling**: use **+ / −** to adjust the overall text size inside the keyboard (remembered across sessions).
- **Open ScripVerse / Manage replacement values**: shortcuts inside the keyboard let you jump back to the main app to manage content.

---

## 5. Security and Unlocking

ScripVerse protects your data with the device's biometrics (Face ID / Touch ID):

- When the device supports biometrics and data exists, the app UI requires authentication after moving to the background, locking the screen, or a cold launch.
- Before the keyboard shows data in a **third-party app** for the first time, you must authorize it via biometrics in the main app. Authorization uses a one-time ticket, so switching to another app or reopening requires re-authorization.
- When the keyboard is invoked **inside the ScripVerse app** (app in the foreground and unlocked), no repeated authentication is needed.
- **Settings → Security** offers **Unlock and Sync with Face ID** and **Lock Now**.

> Biometric authentication happens entirely on your device. ScripVerse never stores or uploads your biometric data.

---

## 6. URL Processing

- Enable **URL Auto-Processing** in **Settings → URL**.
- Once enabled, adding a URL causes ScripVerse to **visit the URL you entered** in the background to fetch the page title and metadata and generate a snapshot for easier recognition and browsing.
- You can track progress in **URL Tasks** from the main menu.

> This is the only scenario in which ScripVerse actively accesses the network, and it only visits URLs you entered yourself — with no tracking or third-party analytics.

---

## 7. Usage Statistics

The **Statistics** item in the main menu shows privacy-free usage counters to help you understand your own usage:

- Number of app opens
- Number of entries added (one addition counts as one)
- Number of entries deleted
- Number of keyboard insertions (tapping an entry and writing it to the target counts as one)
- Number of characters inserted via the keyboard
- Statistics start time and last update time

> Statistics contain no location, device identifiers, input content, or any other private information — only usage counts.

---

## 8. Settings Overview

| Group | Item | Description |
| --- | --- | --- |
| General | Appearance | System / Light / Dark |
| General | Language | System / English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Español / Deutsch / Français (the interface refreshes instantly after switching) |
| General | Category Management | Add, rename, delete, reorder categories |
| Info | Separator Management | Manage common separators |
| URL | URL Auto-Processing | Fetch title and more in the background when adding a URL |
| Scrip | Replacement Value Management | Manage placeholder replacement values |
| Security | Unlock & Sync with Face ID / Lock Now | Biometrics and manual locking |

---

## 9. Data and Privacy

- All content data is stored locally on the device (SQLite database).
- The main app and the keyboard share a **read-only** data snapshot via an App Group; the keyboard does not record what you type.
- ScripVerse does not integrate any third-party analytics, advertising, or tracking SDKs, and does not collect location data.
- See the *Privacy Policy* (`PrivacyPolicy.en.md`) and the *User Agreement* (`UserAgreement.en.md`) for details.

---

## 10. FAQ

**Q: I can't switch to the ScripVerse keyboard.**
Make sure you added **ScripVerse** in **System Settings → Keyboards**, and enable **Allow Full Access** if you need clipboard reading.

**Q: The keyboard shows no content and asks me to unlock.**
Return to the main ScripVerse app and complete a Face ID authorization once, then try again. No repeated authentication is needed when the keyboard is invoked inside the ScripVerse app.

**Q: The URL title never appears.**
Make sure **URL Auto-Processing** is enabled and you have network connectivity. Check progress in **URL Tasks**.

**Q: Is my data synced to the cloud?**
No. ScripVerse is a local-first app, and your data stays on your device.

**Q: Why does iOS ask me to allow pasting when I open the app?**
That is the clipboard quick add feature: ScripVerse needs to read the clipboard text to prefill the Add screen. You may decline, and nothing will be read.

---

For any questions about this manual or ScripVerse, visit <https://ScripVerse.com/>.
