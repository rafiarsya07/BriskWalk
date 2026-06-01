# 🚶 BriskWalk — Event Registration Form

> A clean, responsive web-based registration form for the BriskWalk walking event — built with vanilla HTML, CSS, and JavaScript, powered by Google Apps Script as the backend.

---

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [License](#license)

---

## 📌 About

BriskWalk is a community walking event registration platform. Participants can fill out their personal details, view payment instructions, upload proof of payment, and submit their registration — all in one page. The form is connected to a Google Apps Script backend that processes submissions and stores data in Google Sheets, with payment proofs uploaded to Google Drive.

---

## ✨ Features

- 📝 **Single-page registration form** — Full name, university, and phone number fields
- 💳 **Payment instructions** — QR code and account details displayed clearly
- 📤 **File upload with auto-compression** — Payment proof images are compressed (resized to max 1400px, converted to WebP at 78% quality) before submission to reduce payload size
- ✅ **Client-side validation** — Required field checks, phone number sanitization, and file size limit (5MB)
- 🔔 **Success/error popup** — User-friendly feedback after form submission
- 📱 **Responsive design** — Works on desktop and mobile
- 🎨 **Custom typography** — Uses Switzer font with a deep purple brand palette

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Google Apps Script |
| Storage | Google Sheets (form data), Google Drive (payment proof) |
| Font | Switzer (OTF) |
| Image Format | WebP (client-side conversion) |

---

## ⚙️ How It Works

```
User fills form
      │
      ▼
Client-side validation
(required fields, file size check)
      │
      ▼
Image compression (canvas API)
→ Resize to max 1400px
→ Convert to WebP (quality: 0.78)
→ Encode as Base64
      │
      ▼
POST request to Google Apps Script URL
(URLSearchParams with form data + base64 image)
      │
      ▼
Apps Script processes submission:
→ Appends row to Google Sheets
→ Uploads image to Google Drive
      │
      ▼
Success popup shown to user
Form is reset
```

---

## 📁 Project Structure

```
BriskWalk/
├── index.html              # Main registration page (HTML + CSS + JS)
└── assets/
    ├── fonts/
    │   ├── Switzer-Regular.otf
    │   └── Switzer-Bold.otf
    └── images/
        ├── logo.webp       # Event logo
        ├── logo.ico        # Favicon
        ├── bg-main.webp    # Background image
        ├── bg-main.png     # Background fallback
        ├── download.ico    # Upload icon
        └── ...             # Other event assets (QR code, icons, dividers)
```

---

## 🚀 Getting Started

### Prerequisites

No build tools required. This project runs as a static website.

- A modern browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code recommended)
- A Google account (to configure the backend)

### Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/rafiarsya07/BriskWalk.git
   cd BriskWalk
   ```

2. **Open in browser**

   Simply open `index.html` in your browser:

   ```bash
   # macOS
   open index.html

   # Windows
   start index.html

   # Linux
   xdg-open index.html
   ```

   Or use a local server for best results (avoids CORS issues with assets):

   ```bash
   # Using Python
   python -m http.server 8000
   # Then open http://localhost:8000
   ```

---

## 🔧 Configuration

### Google Apps Script (Backend)

The form submits data to a Google Apps Script web app. To configure your own:

1. Go to [script.google.com](https://script.google.com) and create a new project
2. Write your script to handle `doPost(e)` — read form data, append to a Sheet, upload file to Drive
3. Click **Deploy → New Deployment → Web App**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Copy the deployment URL
5. In `index.html`, replace the `scriptURL` variable with your own URL:

   ```javascript
   const scriptURL = "https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec";
   ```

### Event Details

Event metadata (date, location, registration fee) is displayed in the `.event-meta` section of `index.html`. Update these values to match your event:

```html
<span class="event-meta-value">Sunday, DD Month YYYY</span>
<span class="event-meta-value">Your Event Location</span>
```

---

## 🌐 Deployment

### GitHub Pages (Free & Easy)

1. Push your code to a GitHub repository
2. Go to **Settings → Pages**
3. Under **Source**, select `main` branch and `/ (root)` folder
4. Click **Save** — your site will be live at:

   ```
   https://yourusername.github.io/BriskWalk/
   ```

### Other Options

- **Netlify** — drag and drop your project folder at [netlify.com](https://netlify.com)
- **Vercel** — connect your GitHub repo at [vercel.com](https://vercel.com)
- **Shared Hosting** — upload all files via FTP/cPanel File Manager

---

## 📄 License

This project is for event use only. All rights reserved © BriskWalk.
