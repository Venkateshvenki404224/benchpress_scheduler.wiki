Use this page when you want your bookings in a spreadsheet, for your own records or to share them. At the end, you have a file on your computer with one row for each booking. Time needed: about 3 minutes.

**Who:** Hosts, team managers and the workspace admin, that is, anyone who can open **Reports**. A host gets their own bookings. A team manager gets their own bookings and those of the teams they manage. If you run the workspace, you get everyone's bookings.

> **Quick version.** Open **Reports** (step 1). Choose a **Period** (step 2). Narrow the list with the other boxes if you want to (step 3). Click **Export CSV** (step 4). Open the file that downloads (steps 5 and 6). Read the note at the foot of the page to know which time zone the dates use (step 7). The Steps section shows each screen.

> **In plain words.**
> - A *CSV file* is a plain table saved as one file. Each line is one booking and each column is one fact about it. A spreadsheet program opens it as a normal table. CSV stands for comma-separated values, but you do not need to know more than this.
> - *UTC* is the world's reference clock. It is the same everywhere, so it is the safe way to compare times between countries. London in winter is the same as UTC. A time in UTC ends with the letter `Z`, for example `2026-11-05T10:00:00Z`.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Admin) are practice data on most pictures. They are invented. In your own workspace, you see your own names and numbers.

**There is no print button.** Benchpress Scheduler has no button that prints a report. To get a printed list, export the file, open it in your spreadsheet program and print it from there.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Have a spreadsheet program on your computer. Most computers have one. Double-clicking the file usually opens it.
- Know which days you want. The file holds only the days of the **Period** you choose.

## Steps

1. Find **Reports** in the menu at the side of the screen. It is the fourth icon from the top, a small bar chart. Hold the mouse over an icon to see its name. Click it. The **Reports** screen opens.
2. Click the **Period** box (marker 1 in Figure 1) and choose the days you want, for example **Last 30 days**. The dates next to the title **Reports** show the days you chose.
3. Look at the **Event type**, **Team** and **Host** boxes under the title, if you see them. The file follows them. Leave them on **All ...** to get every booking.
4. Click **Export CSV** (marker 2). Click it once. A message says **Export downloaded**.

   The button is greyed out when there is nothing to export, for example when the screen says **No bookings in this period**.

![Reports screen of the workspace admin with Last 30 days chosen. 1 Period, 2 Export CSV.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/bookings/export-bookings-to-a-spreadsheet-01-export-button.png)

*Figure 1. The Reports screen with Last 30 days chosen and the Export CSV button.*

| Marker | What it is |
|---|---|
| 1 | **Period**: the days the file will hold. Choose them before you export (step 2) |
| 2 | **Export CSV**: click once to download the file (step 4) |

5. Find the file on your computer. Your browser saves it, usually in the **Downloads** folder. The name is built from the days you chose, for example `bookings-2026-11-08-to-2026-12-07.csv`.
6. Open the file. Each line is one booking, with these columns:

   - **Booking ID**: a code that names the booking.
   - **Event type**: the kind of meeting.
   - **Host(s)**: who holds the meeting. Several hosts are separated by a semicolon.
   - **Invitee name** and **Invitee email**: your customer.
   - **Start (UTC)**: when the meeting starts, in UTC.
   - **Start (viewer zone)**: when it starts in your own time zone, with the zone's name after it. For example `2026-11-05 15:30 Asia/Kolkata`.
   - **Status**: for example `Completed` or `Cancelled`.
   - **No-show**: `Yes` if you marked the customer as a no-show, otherwise `No`.
   - **Created at (UTC)**: when the customer booked, in UTC.
   - **Cancel reason**: the reason, if a booking was cancelled and one was given.

   The file has a line for each booking of the period, including the cancelled ones. In the practice workspace the **Bookings** tile shows `40` for the period in Figure 1, and the file has 40 lines under its title line.

7. Scroll down to the foot of the **Reports** screen. Read the line that starts `Dates are in` (marker 1 in Figure 2). It names the time zone of the **Start (viewer zone)** column. Use the mouse wheel, or drag two fingers on a touchpad, to scroll.

![Foot of the Reports screen. 1 the line about the dates and the time zone.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/bookings/export-bookings-to-a-spreadsheet-02-footer-note.png)

*Figure 2. The foot of the Reports screen with the line about dates and the time zone.*

| Marker | What it is |
|---|---|
| 1 | The line that starts `Dates are in`: the time zone of the dates, here `Asia/Kolkata`, and the days the change is compared with. Read it |

> **Important.** A file holds at most 10,000 bookings. If your period has more, the screen says **The CSV export holds the first 10,000 bookings.** at the foot. Choose a shorter **Period** and export again for the rest.

## What you should see

You see:

- the message **Export downloaded** (step 4),
- a file in your **Downloads** folder whose name starts with `bookings-` and ends with `.csv` (step 5),
- a table with one line for each booking of the period (step 6).

**Check yourself.** Does the number of lines in the file match the **Bookings** tile of **Reports** for the same period? It should match, apart from the title line.

## If something goes wrong

**The screen says "The export could not be created. Try again."**

The file could not be made, for example because the connection dropped.

1. Wait a few seconds.
2. Click **Export CSV** again.

**Export CSV is greyed out.**

There are no bookings in the period, or you chose **Custom range** and did not choose both dates yet.

1. Click **Period** and choose **Last 90 days**.
2. Set **Event type**, **Team** and **Host** back to **All ...**.

**The times in the file are not the times I expected.**

The file has two start times. **Start (UTC)** is the world's reference clock. **Start (viewer zone)** is your own zone, which is named at the foot of the **Reports** screen (Figure 2). Use the second column for your own clock. To change your zone, see [Set up your profile, time zone and clock](Set-up-your-profile-time-zone-and-clock).

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [See your numbers in Reports](See-your-numbers-in-Reports)
- [Find a booking](Find-a-booking)
- [See everyone's bookings and numbers](See-everyones-bookings-and-numbers)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
