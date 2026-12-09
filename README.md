# 🌱 Omaya Grass Supplies – Billing App

A simple, mobile-first billing app for **Omaya Grass Supplies** (Malaysian grass & Australian grass).
Create a bill, add old unpaid balances, share it with the buyer on WhatsApp, and keep track of who still owes you money.

It is a single `index.html` file. No server, no database, no install. It runs in any modern phone or desktop browser and stores its data on the device.

---

## ✨ Features

- **New bill** – buyer name, WhatsApp number, address, date, invoice number (auto-numbered `OGS-0001`, `OGS-0002`, …)
- **Items** – Malaysian grass, Australian grass or any other item, with unit, price and quantity
- **Discount and transport charge**
- **Payment method** – Cash, Credit (with due date) or Cheque (cheque no., bank, cheque date)
- **Previous balances (carry-forward)**
  - Unpaid earlier bills of the same buyer are detected automatically and can be added to the new bill with one tick
  - Type any *old balance not in the app* directly on the bill
  - The bill shows: bill total → previous balance → grand total → paid → balance due
- **Dues tab** – every buyer who still owes money, with the total and the unpaid bills
  - **Receive payment** (applied to the oldest bill first)
  - **Add old balance** for amounts owed from before you started using the app
  - **Remind** – ready-made WhatsApp reminder message
- **History tab** – search all bills, filter unpaid, re-open, re-share or delete
- **Sharing** – WhatsApp link, any app via the phone share sheet, bill as a picture (PNG), or copy the text
- **Backup / restore** – export all data to a `.json` file and import it again
- **Info page** – creator profile and disclaimer

## 🚀 Quick start

1. Download `index.html`.
2. Open it in **Chrome** on your phone or computer.
3. (Optional) In Chrome choose **⋮ → Add to Home screen** to use it like an app.

## 📱 How to use

### Make and send a bill
1. **New bill** tab → enter the buyer, items, quantity and price.
2. Choose **Cash / Credit / Cheque** and enter the amount paid.
3. Tap **📲 Share bill (WhatsApp)** and pick WhatsApp, the share sheet, or the bill image.

### Old (previous) balances
- If the buyer already has unpaid bills in the app, a yellow **Unpaid from earlier** box appears. Leave **Add to this bill** ticked and the amount is carried onto the new bill.
- If the buyer owed you money before using the app, type it into **Old balance not in the app**, or add it permanently from **Dues → Add old balance**.
- Once an old bill is carried onto a new bill, it is not counted twice.

### Receive a payment later
**Dues** tab → **💵 Receive** → enter the amount. It is deducted from the oldest unpaid bill first. Tick *Send a WhatsApp receipt* if you want to message the buyer.

## 💾 Where is my data stored?

Everything is saved in the browser's local storage **on that device only**. Nothing is uploaded anywhere.

- Clearing browser data, using a different browser, or changing phones will not carry your bills with you.
- Use **Info → Export backup** regularly and keep the file safe (Google Drive, WhatsApp to yourself, etc.).

## 💬 WhatsApp sharing notes

- The **WhatsApp** button opens `https://wa.me/<number>?text=…`. Sri Lankan numbers such as `0771234567` are converted to `94771234567` automatically.
- Links to other apps are often blocked when a page is opened inside another app's preview (chat apps, file previewers). If WhatsApp does not open, use **Share via…**, copy the text, or open the page in Chrome.
- Hosting the app on **GitHub Pages** (below) gives it a normal `https://` address, which is the most reliable way to share.

## 🌐 Publish on GitHub Pages

1. Create a new repository on GitHub, e.g. `omaya-grass-billing`.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute your app is live at `https://<your-username>.github.io/omaya-grass-billing/`.
6. Open that link in Chrome on your phone and use **Add to Home screen**.

> Data is stored per address. Always open the app from the same link so your bills are in one place.

## 🗂 Project structure

```
omaya-grass-billing/
├── index.html   # the whole app (HTML + CSS + JavaScript, creator photo embedded)
└── README.md    # this file
```

## 🛠 Tech

Plain HTML, CSS and JavaScript. No frameworks and no build step. Data in `localStorage` (`ogs2_records`, `ogs2_counter`).

## 🗺 Roadmap

- [ ] Customer statement (all bills and payments of one buyer as PDF)
- [ ] Price list for Malaysian / Australian grass
- [ ] Company logo and phone numbers on the bill
- [ ] Android app (APK) version

## ⚠️ Disclaimer

The bills, balances, calculations and other data in this app are general record-keeping aids only and are not guaranteed to be accurate. All data is stored only in the browser on the device where the app is used, and may be lost if browser data is cleared or the device is changed, so take backups regularly. The creator takes no responsibility for any error, dispute, unpaid amount or loss arising from using this app. Verify every bill and balance yourself before sending it to a buyer or relying on it.

## 👤 Author

**W. Suranga Chaminda** – creator of this app.

## 📄 License

Add a `LICENSE` file of your choice (for example MIT) if you want others to reuse the code. Without one, all rights are reserved by the author.
