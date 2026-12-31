# Carton Return Tracker

The website and API deploy together on Vercel. Supabase is the live database
for dispatches, shifts, returns, receipts, and settings.

## Set up Supabase

1. Create a Supabase project.
2. In the Supabase SQL Editor, run [`supabase/schema.sql`](./supabase/schema.sql)
   to create the app tables and lock them to server-side access.
3. In **Project Settings → API**, copy the project URL and the `service_role`
   key. Keep the service key private; never put it in browser code or share it.
4. In Vercel **Settings → Environment Variables**, add:
   - `SUPABASE_URL`: the Supabase project URL.
   - `SUPABASE_SERVICE_ROLE_KEY`: the project’s `service_role` key.
5. Keep `AUTH_SECRET` and the existing warehouse/Seasoning password variables
   `AUTH_PASSWORD_KADUNA`, `AUTH_PASSWORD_OTA`, `AUTH_PASSWORD_PHC`, and
   `AUTH_PASSWORD_SEASONING` configured in Vercel. Set separate Sorting Team
   passwords in Vercel as `AUTH_PASSWORD_SORTING_OTA`,
   `AUTH_PASSWORD_SORTING_PHC`, and `AUTH_PASSWORD_SORTING_KADUNA`. Do not put
   passwords in the repository.
6. Apply variables to Production (and Preview if needed), redeploy, then sign
   in as Seasoning and verify that the dashboard loads.

This uses a fresh Supabase database. Existing Google Sheets and legacy Upstash
records are not copied automatically; keep the Google Sheet as a backup until
the new app has been verified.

## Connect Excel with Power Query

The read-only endpoint at `/api/export?kind=...` returns JSON for `dispatch`,
`shifts`, `returns`, or `receipts`. It requires the `x-export-token` header and
does not expose the Supabase service-role key. To enable it, create a separate
random token and add it to Vercel as `EXCEL_EXPORT_TOKEN`; do not reuse an app
login password or a Supabase key. In PowerShell, generate a random token with:

```powershell
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes)
```

Copy the output directly to the Vercel variable; do not send it in chat or
commit it to the repository. Redeploy after adding the variable.

In Excel Desktop, create a blank query using **Data → Get Data → From Other
Sources → Blank Query → Advanced Editor**. Replace the example domain and
token, then use this Power Query M query (change `kind` for each table):

```powerquery
let
    Data = Json.Document(
        Web.Contents(
            "https://YOUR-VERCEL-DOMAIN/api/export?kind=dispatch",
            [Headers = [#"x-export-token" = "YOUR_EXCEL_EXPORT_TOKEN"]]
        )
    ),
    Rows = Table.FromRecords(Data)
in
    Rows
```

Name the query, choose **Close & Load**, and repeat for the other three kinds.
In Excel Desktop, open **Data → Queries & Connections**, right-click each query,
choose **Properties → Usage**, and enable **Refresh data when opening the file**
to refresh automatically whenever the workbook opens. Use **Data → Refresh All**
to fetch current rows manually. This is a refreshable snapshot, not an instant
live connection. Excel for the web support depends on the tenant and connector
capabilities.
Test refresh in the client your team will use. The query contains the export
token, so only share the workbook with trusted users; the response includes
dispatch, return, and receipt details such as driver names and phone numbers.
Rotate the token in Vercel if the workbook is shared beyond its intended
audience.

## Data and access

The database stores records in `carton_records` and the alert threshold in
`carton_settings`. Shift lines are limited by factory: OTA 1–6, PHC 1–9, and
KADUNA 1–6. OTA and Kaduna use shifts 1 and 2; PHC uses shifts 1, 2, and 3.
Out-of-range historical shifts remain stored but are hidden from the app and
Excel exports.

WAREHOUSE accounts use the existing factory passwords and retain their
current website access. On the shift log, they select a line and shift already
entered by the Sorting Team, then add only Total cartons consumed. SORTING TEAM
members select their factory and team at login; each factory has its own
Sorting Team password. Sorting Team accounts access only the shift log, where
members enter their name and Good/Bad counts. They cannot view Total. The
sorter name is a dropdown at OTA (Kingsley, Ayo), PHC (Jollof, Chicken,
Onion), and Kaduna (Innocent, Anthony). Both teams' entries are paired by
factory, date, line, and shift. Good and Bad counts are included in dashboard
totals as soon as the Sorting Team enters them. Total is entered independently
and does not need to be present or equal Good + Bad.
Kaduna retains its separate Sorting Team login. Its Shift log includes
Good/Bad counts, Used cartons, and the sorter name, with Used shown as a table
column. Kaduna warehouse shows the `Noodle shift log` as a read-only list and
cannot enter or edit shift totals from that tab. OTA and PHC sorting teams keep
their existing separate logins.
Where edit actions are available, a delete action is also available. Deleting
a shift removes the whole paired record, including both teams' values.

Seasoning retains one login and its existing dashboard, can manage all
factories, and records monthly dispatched carton totals by factory without
truck or waybill details. OTA dispatch forms omit truck and waybill details;
OTA return tracking records only date/time and carton quantity. PHC and Kaduna
return tracking include truck, driver, phone, waybill, and ETA details. OTA
return entries also omit truck and waybill in Seasoning's sorting-receipt
selector and table. OTA can view dispatch entries, while Seasoning manages
dispatches.
Seasoning sorting records keep truck acceptance and sorting completion as
separate dates. Accepted and rejected carton counts are entered manually and
are not calculated from, or restricted by, the dispatched carton total.
Truck acceptance can be logged before sorting starts. Those cartons appear in
a pending-sorting list until the sorting completion date and manual carton
counts are entered.
Factory and Seasoning dashboards compare monthly accepted/returned cartons
with Seasoning dispatches for the same month. Annual figures use the January
through December calendar year. The dashboard refreshes its period labels when
the month changes and includes the year in the previous-month label. Factory
dashboards include recovery-rate analysis for sorting performance. MTD is the
default period; the period dropdown also provides last
month, YTD, and all-time views. The breakdown dropdown shows all shifts or
analysis by line, shift, and sorter team with summary figures and bar visuals.
The Seasoning account also has a Comprehensive report tab with MTD and YTD
performance for OTA, PHC, Kaduna, and the combined all-factories total. Each
period's table and visual charts stay grouped together, with YTD below MTD.
On the Seasoning dashboard, each factory card shows that factory's good cartons
currently waiting to be returned to Seasoning.
The Comprehensive report also provides factory-specific monthly email drafts
for manual sending. Each draft uses the previous month's performance plus YTD
figures and includes the configured manager recipient and shared CCs.
Each factory email card also provides Print / Save as PDF. The browser print
dialog can save the formatted report as a PDF for manual attachment in Outlook.
Mailto links can open recipients, CC, subject, and body, but cannot attach a
PDF automatically.
dashboards also list accepted returns awaiting sorting, including pending
carton totals; OTA omits truck and waybill details. Factory dashboards retain
the recent returns list.
Sessions expire after eight hours. To change a password, update the matching
`AUTH_PASSWORD_*` value in Vercel and redeploy.

## Deploy on Vercel

Use the repository root as the project root and the **Other** framework preset.
The checked-in `vercel.json` builds the static site into `public`; Vercel
deploys `api/handler.js` as the `/api/handler` serverless function. No separate
server is needed.
