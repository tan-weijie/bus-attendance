# Bus attendance

A small web app for taking school bus attendance on a phone: tick each student as they board, see who is still missing, and keep each student's class, block and contact number at hand.

It is a single `index.html` with no server and no database.

## Your data stays on your device

Student names, contact numbers and attendance are saved in the browser you use (localStorage). None of it is uploaded, and none of it is in this repo. This means:

- Each phone or browser keeps its own list. Import the CSV once on each device.
- Clearing browser data erases the list. Use **Download backup** now and then, and **Restore backup** to bring it back.
- On iPhone, use Safari's **Add to Home Screen** (Share button → Add to Home Screen). Safari can clear saved data for sites you haven't opened in about a week, but Home Screen apps are exempt. The app gets a yellow bus icon labelled "Bus" and opens full screen.
- A Home Screen app usually keeps its own data, separate from Safari's, so it may start empty. In Safari, tap **Download backup**, then in the Home Screen app tap **Restore backup** and choose that file. If you haven't taken attendance yet, you can just **Import CSV** in the Home Screen app. After that, always open it from the icon.

## Importing students

Click **Import CSV** and choose a spreadsheet saved as CSV (in Google Sheets: File → Download → Comma-separated values).

- It needs a column headed **Name**.
- Columns headed **CS** or **Class**, **Blk**, **Contact** and **Trip** are read too, if present.
- **Trip** can be "Both", "Pick-up only" or "Going", or "Drop-off only" or "Return". A blank or missing Trip means both ways.
- Title rows above the header, extra columns and blank rows are ignored.
- Importing again matches students by name: new students are added and changed details are updated. Nobody is removed or duplicated.

## Using it

- **Going / Return**: the going (pick-up) and return (drop-off) trips are tracked separately. Each lists only the students who take that trip and has its own ticks. The app opens on Going before noon and on Return after. Set a student's trip in their edit form: Both, Pick up (going only) or Drop off (return only).
- **Day**: tick students present. Use ‹ › to change the date, and the **Not yet** filter to see who's missing. Students are grouped by primary level, taken from the first number in their class: "2-C" and "6C" go under Primary 2 and Primary 6. If a student's class is known, such as "Class 2-C", it shows on their row.
- **Absent**: when you know a student won't ride, tap **⋯** on their row and choose **Mark absent**. Their box shows a red cross, they leave the **Not yet** list and the trip's total, and the **Absent** filter lists them. An absence counts only for the trip and date you're viewing, so a student absent for Going still rides Return unless marked absent there too. Ticking an absent student's box marks them present. **Mark all present** and **Clear all ticks** leave absent students as they are.
- **Month**: a grid of every day with attendance taken on the selected trip, with totals. Present days show a yellow square and absent days a red cross. **Download CSV** exports it for a spreadsheet, one file per trip: P for present, A for absent, and blank for not marked.
- Tap **⋯** on a student, then **Edit details**, to change their details or remove them, or use **Add student**.

## Running it locally

Open `index.html` in a browser, or serve the folder with any static file server, such as `npx http-server .`.
