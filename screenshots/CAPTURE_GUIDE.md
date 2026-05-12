# Screenshot Capture Guide

*Instructions for capturing portfolio-safe screenshots of Ahmad OS.*

---

## Before Capturing

Use your browser's developer tools or a screenshot tool that supports redaction. The goal is to show the **UI design and capability** without exposing any real personal data.

**Redact or blur before publishing:**
- All dollar amounts and account balances
- Account names and numbers
- Property addresses
- Business entity names and financial figures
- Any names other than "Ahmad" (generic first name is fine)
- Email addresses, phone numbers, API keys
- Document contents in the vault

---

## Recommended Screenshots

### 1. `dashboard.png` — Main Dashboard
**What to capture:** The top-level dashboard showing the module grid / navigation structure.  
**What to redact:** All financial figures, account names, alert content.  
**What to keep visible:** The layout, module cards, navigation sidebar, color scheme.

### 2. `al-workspace.png` — AL Workspace (Chat + File Vault)
**What to capture:** An AL workspace with the folder tree on the left, file list in the center, and chat panel on the right.  
**What to redact:** File names that reveal personal details, chat message content, any visible document text.  
**What to keep visible:** The three-panel layout, folder structure depth, file type icons, chat interface.

### 3. `al-network.png` — AL Dashboard / Network View
**What to capture:** The AL selection screen showing all available ALs with their icons and descriptions.  
**What to redact:** Nothing — this is generic UI.  
**What to keep visible:** All AL cards, icons, names, and the overall grid layout.

### 4. `financials.png` — Financial Overview
**What to capture:** The financial dashboard showing charts, account cards, and net worth visualization.  
**What to redact:** All numbers, account names, institution names.  
**What to keep visible:** Chart shapes (blurred values), card layout, color coding for asset/liability categories.

### 5. `brain-al.png` — Brain AL Cross-Domain Query
**What to capture:** A Brain AL conversation showing a complex cross-domain response (formatted with markdown, tables, etc.).  
**What to redact:** Specific dollar amounts, account names, any sensitive details in the response.  
**What to keep visible:** The response formatting quality, markdown rendering, the nature of the cross-domain synthesis.

### 6. `vault.png` — Vault Interface
**What to capture:** The vault category grid (showing category icons and names, entry counts).  
**What to redact:** All entry titles, any visible credential content.  
**What to keep visible:** The category structure, entry count badges, the locked/secure visual design.

### 7. `morning-digest.png` — Morning Digest (Telegram)
**What to capture:** A morning digest message in Telegram showing the formatted structure.  
**What to redact:** All financial figures, account names, specific alert content.  
**What to keep visible:** The digest structure (sections, formatting, emoji usage), the Telegram interface.

### 8. `mobile-telegram.png` — Mobile / Telegram Interaction
**What to capture:** A voice or text interaction with an AL via Telegram on mobile.  
**What to redact:** Message content, any personal details in the response.  
**What to keep visible:** The interaction pattern, response formatting, the bot interface.

---

## Recommended Tool

Use **CleanShot X** (Mac) or **ShareX** (Windows) for built-in blur/redaction before export. Alternatively, use Figma or Canva to overlay blur rectangles on top of exported screenshots.

---

## File Naming Convention

```
screenshots/
├── 01-dashboard.png
├── 02-al-workspace.png
├── 03-al-network.png
├── 04-financials.png
├── 05-brain-al.png
├── 06-vault.png
├── 07-morning-digest.png
└── 08-mobile-telegram.png
```

---

*Once captured, update the screenshot table in README.md with the actual file paths.*
