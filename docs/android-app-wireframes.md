# PDF Tools – All in One Converter (Android) UX Wireframes

## 1) Product Vision
A modern Android utility app focused on **fast, offline, privacy-first** PDF and image workflows.

Primary flow for each tool:
**Select File → Choose Settings → Preview → Process → Download/Share**

---

## 2) Information Architecture

### Bottom Navigation
1. **Home** – dashboard, recent jobs, quick actions
2. **Tools** – full categorized tool list
3. **Files** – built-in file manager + recent output
4. **Settings** – language, privacy, lock, cache, premium

### Core Tool Modules
- Image to PDF
- PDF to Image
- Merge PDFs
- Resize/Compress PDF
- Resize Images
- Rotate/Orientation
- PDF Password Remover (Unlock PDF)

---

## 3) Home Screen Wireframe

```text
┌──────────────────────────────────────────────┐
│ [☰] PDF Tools – All in One Converter    [👑] │
│ Good evening, Alex 👋                        │
│ 100% Local Processing • Offline              │
├──────────────────────────────────────────────┤
│ Search tools... [🔎_______________________]   │
├──────────────────────────────────────────────┤
│ Quick Actions                                 │
│ ┌──────────────┐ ┌──────────────┐            │
│ │ Image → PDF  │ │ Merge PDFs   │            │
│ └──────────────┘ └──────────────┘            │
│ ┌──────────────┐ ┌──────────────┐            │
│ │ PDF → Image  │ │ Compress PDF │            │
│ └──────────────┘ └──────────────┘            │
├──────────────────────────────────────────────┤
│ Tool Categories                               │
│ ┌──────────────────────────────────────────┐  │
│ │ 📷 Image Tools      3 tools         >    │  │
│ └──────────────────────────────────────────┘  │
│ ┌──────────────────────────────────────────┐  │
│ │ 📄 PDF Utilities     5 tools         >    │  │
│ └──────────────────────────────────────────┘  │
├──────────────────────────────────────────────┤
│ Recent Files                                  │
│ • invoice_merged.pdf     2m ago         [↗]  │
│ • scan_pages.zip         15m ago        [↗]  │
│ • resized_images/        1h ago         [↗]  │
├──────────────────────────────────────────────┤
│ [Home]    [Tools]    [Files]    [Settings]   │
└──────────────────────────────────────────────┘
```

### Home UX Notes
- Use elevated cards with subtle shadows and rounded corners (16dp).
- Show “Premium” chip on features locked in free plan.
- Keep recent files tappable for re-open/share.

---

## 4) Tool Screen Wireframe (Example: Image to PDF)

```text
┌──────────────────────────────────────────────┐
│ ← Image to PDF                    [Help ?]    │
├──────────────────────────────────────────────┤
│ Stepper: 1 Select • 2 Settings • 3 Preview • │
│          4 Process • 5 Export                │
├──────────────────────────────────────────────┤
│ [Step 1: Select Files]                        │
│ ┌──────────────────────────────────────────┐  │
│ │ + Add Images (JPG, PNG, WEBP)           │  │
│ └──────────────────────────────────────────┘  │
│                                              │
│ Selected (4)                                  │
│ ☰ img_001.jpg                          [✕]   │
│ ☰ img_002.png                          [✕]   │
│ ☰ img_003.webp                         [✕]   │
│ ☰ img_004.jpg                          [✕]   │
│ (Drag to reorder)                             │
├──────────────────────────────────────────────┤
│ [Back]                         [Next: Settings]│
└──────────────────────────────────────────────┘
```

### Settings variants per tool
- **Image to PDF:** page size (A4/Letter), orientation, margins
- **PDF to Image:** page range selector, format JPG/PNG, quality slider
- **Merge PDFs:** add multiple docs + drag reorder
- **Compress PDF:** Low / Medium / High, page size override
- **Resize Images:** %, custom width×height, batch toggle
- **Rotate PDF:** page scope (all/selected), angle 90/180/270
- **Unlock PDF:** password input + warning + save as new file toggle

---

## 5) Conversion Screen Wireframe (Processing State)

```text
┌──────────────────────────────────────────────┐
│ ← Merge PDFs                                 │
├──────────────────────────────────────────────┤
│ Processing...                                 │
│                                              │
│              ◜██████████◝                    │
│              █   72%   █                     │
│              ◟██████████◞                    │
│                                              │
│ Optimizing pages                              │
│ File 2 of 5                                   │
│ Elapsed: 00:14                                │
│ Remaining: ~00:05                             │
│                                              │
│ [Run in background]      [Cancel]             │
├──────────────────────────────────────────────┤
│ Tip: Keep app open for fastest processing     │
└──────────────────────────────────────────────┘
```

### Motion & Feedback
- Circular or linear animated progress with stage labels.
- Haptic feedback on completion (optional in settings).
- Snackbar for small statuses (e.g., “Saved to Downloads”).

---

## 6) Result Screen Wireframe

```text
┌──────────────────────────────────────────────┐
│ ✓ Conversion Complete                         │
├──────────────────────────────────────────────┤
│ ┌──────────────────────────────────────────┐  │
│ │ Preview                                  │  │
│ │ [PDF Thumbnail / Image Grid]             │  │
│ └──────────────────────────────────────────┘  │
│                                              │
│ Output: merged_report.pdf                    │
│ Size: 4.2 MB  •  Pages: 26                   │
│ Saved to: /Internal Storage/PDF Tools/       │
│                                              │
│ ┌──────────────────────────────────────────┐  │
│ │ Download / Save As                       │  │
│ └──────────────────────────────────────────┘  │
│ ┌──────────────────────────────────────────┐  │
│ │ Share                                    │  │
│ └──────────────────────────────────────────┘  │
│ [Open File]   [Convert Another]               │
└──────────────────────────────────────────────┘
```

---

## 7) Security & Privacy UX Components

### Unlock PDF Warning Block
```text
⚠ Security Notice
Only unlock PDFs you own or have permission to modify.
```

### Privacy Indicators
- “100% Local Processing” badge shown on Home + Settings.
- No cloud iconography in tool steps to reinforce offline behavior.
- Clear cache action with size preview and confirmation modal.

### App Lock
- Options: PIN, Fingerprint, or both.
- Auto-lock timeout: immediate / 1 min / 5 min.

---

## 8) Modern Color Palette (Material 3 Friendly)

### Light Theme
- **Primary:** `#2563EB` (Royal Blue)
- **On Primary:** `#FFFFFF`
- **Secondary:** `#14B8A6` (Teal)
- **Background:** `#F8FAFC`
- **Surface:** `#FFFFFF`
- **Surface Variant:** `#EEF2FF`
- **Text Primary:** `#0F172A`
- **Text Secondary:** `#475569`
- **Success:** `#16A34A`
- **Warning:** `#F59E0B`
- **Error:** `#DC2626`

### Dark Theme
- **Primary:** `#60A5FA`
- **Secondary:** `#2DD4BF`
- **Background:** `#0B1220`
- **Surface:** `#111827`
- **Surface Variant:** `#1F2937`
- **Text Primary:** `#E5E7EB`
- **Text Secondary:** `#9CA3AF`

### Monetization Accent
- **Premium Gold:** `#FBBF24` for badges and upsell CTAs.

---

## 9) Icon Style Suggestions
- Use **rounded outline icons** (Material Symbols Rounded / Phosphor Rounded).
- Maintain consistent 24dp stroke-based icon family.
- Suggested icons:
  - Home: `home_rounded`
  - Tools: `build_circle`
  - Files: `folder_rounded`
  - Settings: `settings_rounded`
  - Convert: `autorenew_rounded`
  - Merge: `join_full`
  - Security: `shield_lock`

Icon behavior:
- Active tab icon filled + primary color.
- Inactive tab icon outline + muted gray.

---

## 10) Multi-language UX (EN / हिंदी / తెలుగు)
- Language selector in first-run + Settings.
- Keep labels concise for small-screen fit.
- Ensure button texts avoid truncation in Hindi/Telugu.
- Store language preference locally and apply without restart.

---

## 11) Premium vs Free UX

### Free
- Ads shown on Home and Result screens (non-blocking placements).
- Limited batch operations and slower processing queue.

### Premium
- No ads
- Unlimited tools usage
- Fast processing mode
- Full batch operations

Upsell points:
- Tool-level lock cards
- Result screen “Process faster with Premium” card
- Settings subscription section
