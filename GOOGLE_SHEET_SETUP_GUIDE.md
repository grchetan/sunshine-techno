# 📊 Google Sheet Integration Setup Guide — Sunshine Techno System

Follow these simple 4 steps to automatically send all "Send an Enquiry" form leads from your website into a Google Sheet in real time.

---

## 🛠️ Step 1: Create a Google Sheet

1. Go to [Google Sheets](https://sheets.google.com/) and create a new blank spreadsheet.
2. Name the spreadsheet: **`Sunshine Techno System - Leads`**.
3. In Row 1, add these exact column headers in columns A to G:
   * **A1:** `Timestamp`
   * **B1:** `Full Name`
   * **C1:** `Phone Number`
   * **D1:** `Email`
   * **E1:** `Interested Course`
   * **F1:** `Training Mode`
   * **G1:** `Message`

---

## 📜 Step 2: Add Google Apps Script

1. In your Google Sheet, click **Extensions** in the top menu bar -> click **Apps Script**.
2. Delete any default code in the editor and **paste the following script**:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();

    // Ensure Headers exist if sheet is empty
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        "Timestamp",
        "Full Name",
        "Phone Number",
        "Email",
        "Interested Course",
        "Training Mode",
        "Message"
      ]);
    }

    var data = {};
    if (e.parameter && e.parameter.name) {
      data = e.parameter;
    } else if (e.postData && e.postData.contents) {
      try {
        data = JSON.parse(e.postData.contents);
      } catch (err) {
        data = e.parameter || {};
      }
    }

    // Format IST Timestamp
    var timestamp = new Date().toLocaleString("en-IN", { timeZone: "Asia/Kolkata" });
    var name = data.name || "";
    var phone = data.phone || "";
    var email = data.email || "";
    var course = data.course || "";
    var mode = data.mode || "";
    var message = data.message || "";

    // Append Row
    sheet.appendRow([timestamp, name, phone, email, course, mode, message]);

    return ContentService
      .createTextOutput(JSON.stringify({ status: "success", message: "Lead saved successfully" }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch (error) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: "error", message: error.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

3. Click the 💾 **Save** icon (Ctrl + S / Cmd + S).

---

## 🚀 Step 3: Deploy as Web App

1. Click the blue **Deploy** button (top right) -> Select **New deployment**.
2. Click the ⚙️ gear icon next to "Select type" -> Select **Web app**.
3. Configure the following options:
   * **Description:** `Sunshine Leads Collector`
   * **Execute as:** `Me (your-email@gmail.com)`
   * **Who has access:** `Anyone` *(CRITICAL: Must select 'Anyone' so website forms can submit without login prompt)*
4. Click **Deploy**.
5. Grant permissions if prompted (Click *Authorize access* -> Select your Google Account -> Click *Advanced* -> Click *Go to Untitled project (unsafe)* -> Click *Allow*).
6. Copy the **Web App URL** generated (it looks like `https://script.google.com/macros/s/AKfycbx.../exec`).

---

## 🔗 Step 4: Paste Web App URL in Website Code

1. Open `js/data.js` in your code editor.
2. Paste your copied Web App URL inside `siteConfig.googleSheetAppUrl`:

```javascript
  googleSheetAppUrl: 'https://script.google.com/macros/s/AKfycbx...YOUR_URL_HERE.../exec',
```

3. Save `js/data.js`.

**Done! 🎉** Any lead submitted through the enquiry form will now automatically populate into your Google Sheet instantly!
