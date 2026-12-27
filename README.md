# Pineapple Tarts Order Page

A small order page for homemade CNY pineapple tarts. Customers choose how many bottles and a pickup week, then pay by PayNow QR. Orders land in a Google Sheet. It runs free on GitHub Pages and Google Sheets, with no server and no monthly cost.

## How it works

```
Customer's phone                      Google (free)
┌──────────────────┐   order    ┌──────────────────────────┐
│ index.html       │ ─────────▶ │ Apps Script (Code.gs)    │
│ on GitHub Pages  │ ◀───────── │  checks stock, writes row│
│ (form + PayNow   │  order no. │ Google Sheet: Orders,    │
│  QR + photos)    │            │  Summary                 │
└──────────────────┘            └──────────────────────────┘
```

1. Customer enters name, phone, number of bottles and preferred pickup week.
2. The backend checks there is stock, saves the order and returns a random order number like `PT-48271`. It is random on purpose, so customers can't tell how many orders came before theirs.
3. The page shows a **PayNow QR** with the exact amount and the order number as the reference. People press-and-hold to save it, then upload it in their banking app.
4. "I have paid!" or "I'll pay later" is recorded against the order. **You** confirm real payments by matching the order number in your bank app, then tick **Paid?** in the Sheet.

Customers never see how many bottles are left. They only see "Sold out" or a week marked "(full)".

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page (form, QR, settings in the `CONFIG` block at the top of the script) |
| `Code.gs` | Google Apps Script backend. Paste into the Sheet, never uploaded to GitHub |
| `paynow.jpg` | Your own PayNow QR image, shown on the payment screen |
| `background-header.jpg` | Header photo (cropped from `background.jpg` so the star-shaped tart isn't visible) |
| `container.webp` | Cut-out photo of the container so people see the size (optional) |
| `SETUP.md` | First-time setup and deploy steps |

## First-time setup
Follow [SETUP.md](SETUP.md). It takes about 30 minutes: create the Sheet, paste `Code.gs`, deploy it, paste the web app link into `appsScriptUrl`, then publish on GitHub Pages.

## What updates itself every year
Nothing to edit for these:

- **The year.** The title says "Pineapple Tarts 2027" and flips to 2028 once CNY 2027 has passed. It always plans for the *next* CNY.
- **The CNY date.** Taken from a built-in table (2025–2040). Beyond 2040 it falls back to the browser's calendar, which is occasionally one day off, so set `cnyDate` by hand then.
- **The pickup weeks.** Three Monday–Sunday weeks ending on the last pickup day, which is the day before CNY eve (CNY minus 2 days). For CNY 2027 (6 Feb) that gives 18–24 Jan, 25–31 Jan, 1–4 Feb. They're recalculated from the date, so e.g. 2029 shows 22–28 Jan, 29 Jan–4 Feb, 5–11 Feb.
- Edge case: if the last pickup day is a Monday the last "week" is a single day (e.g. "24 Jan"). It still works. You can reduce `numWeeks` or change `lastPickupDaysBeforeCny` if you don't like it.

## Each year: checklist (about 5 minutes)

1. **Nothing to reset.** Every order is stamped with its season (year) in the `Season` column, so all years live together in the one `Orders` tab. Caps and the Summary top block count the current season only. Order numbers are random and never reused. The `Summary` tab also has an **All years** table. To look at one year, filter the `Season` column in `Orders`.
2. **Set your numbers** at the top of `Code.gs`: `TOTAL_CAP` (bottles you'll make), `PRICE`, and `WEEK_CAPS` (e.g. `{ 1: 30 }` = 30 bottles in pickup week 1; `{}` = no per-week limit). Then **Deploy > Manage deployments > pencil > New version > Deploy**.
3. **Check `index.html` CONFIG:** `pricePerBottle` (must match `PRICE` in `Code.gs`), `containerCaption`, photos. Replace `background-header.jpg` / `container.webp` if you have new photos.
4. **Check the pickup weeks** shown on the live page look right. Adjust `numWeeks` / `lastPickupDaysBeforeCny` if needed. Edit the file on GitHub (pencil icon > Commit) and it updates in a minute or two.
5. **Test order**: place one, check it appears in the Sheet, scan the QR with your own banking app (don't pay), set the row Status to `Cancelled`.
6. **Post the link on your IG story.** To close at 24 hours, either uncomment `CUTOFF` in `index.html` or `CLOSE_AT` in `Code.gs` (see below).

## Settings reference

**`index.html` > `CONFIG`**

| Setting | Meaning |
|---|---|
| `title` | Page title. `{year}` is filled in automatically |
| `pricePerBottle` | Price per bottle, used for the total and the QR amount |
| `paynowMobile` | PayNow mobile number, in the QR |
| `merchantName` | Name shown in the banking app (max 25 characters) |
| `numWeeks`, `lastPickupDaysBeforeCny`, `flexibleLabel` | Pickup weeks (see above) |
| `cnyDate` | Optional override like `"2027-02-06"`. Leave `""` for automatic |
| `ownQrImage` | Leave empty (recommended): the page generates a PayNow QR that already contains the amount and order number. Or give the name of your own fixed QR image (e.g. `paynow.jpg`); then the customer has to type the amount and order number themselves |
| `containerImage`, `containerCaption` | Photo and size description shown above the bottle stepper |
| `appsScriptUrl` | The web app link from your deployed Apps Script. Must be set, or orders can't be placed |
| `CUTOFF` (commented out) | Uncomment and set a date/time to stop taking orders then |

**`Code.gs` > `CONFIG`**

| Setting | Meaning |
|---|---|
| `TOTAL_CAP` | Total bottles you'll sell (0 = unlimited). Enforced on the server, first come first served |
| `PRICE` | Price per bottle, used in the Sheet totals |
| `WEEK_CAPS` | Optional cap per pickup week number, e.g. `{ 1: 30 }` |
| `CLOSE_AT` (commented out) | Uncomment to close orders at a time on the server |

## Running the 24 hours
- The **Summary** tab shows bottles ordered, bottles left, money received and money owed.
- Match payments by the order number in the PayNow reference, then tick **Paid?**.
- Order but never paid? Set Status to `Cancelled` to free those bottles.
- Check the **Notes** column: customers can say which days or times don't work for them. Fill in **Assigned pickup** once you've agreed a day and time with each person.

## Good to know
- Free tier limits are far above what a few dozen orders need.
- The PayNow number is visible to people placing orders (it's in the QR). The Sheet and names/phone numbers are private to you.
- The page can't see whether a payment went through. "I have paid!" is the customer's word, not proof.
- Stock checks run one order at a time, so two people can't take the last bottles together.
- After any change to `Code.gs`, redeploy a **new version** (Deploy > Manage deployments) or the live backend keeps the old code.
- File names on GitHub Pages are case-sensitive (`container.webp` is not `Container.webp`).

## Troubleshooting
| Problem | Check |
|---|---|
| GitHub Pages shows 404 | Settings > Pages is set to `main` / root; wait a few minutes; `index.html` is at the top level of the repo; repo is public |
| "Sorry, something went wrong" on every order | `appsScriptUrl` in `index.html` is empty or wrong |
| Order fails or nothing appears in the Sheet | Web app is deployed as "Execute as: Me", "Anyone"; you redeployed a new version after editing; you ran `setup` once |
| Photos missing | File names/case match; files were uploaded to GitHub |
| Wrong year or weeks | Set `cnyDate` in `CONFIG` to override |
