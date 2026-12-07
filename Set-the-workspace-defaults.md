Use this page when you want to set the week start, the clock style, and the starting notice and booking window for new event types. At the end, you know what each default does and what it does not do. Time needed: about 5 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin.

> **Quick version.** Open **Workspace** (step 1). Look at **Default time zone**, **Week starts on** and **Time format** (step 2). Look at **Minimum notice** and **Booking window** (step 3). Click **Save** (step 4). A message says **Workspace settings saved** (step 5).

> **In plain words.**
> - A *default* is a value that is used when nothing else has been chosen.
> - A *time zone* is the clock of one part of the world. A meeting at 10:00 in London is at 15:30 in India.
> - *Minimum notice* is how long before a meeting starts that people can still book it.
> - The *booking window* is how far ahead people can book.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Co Consulting) are practice data on most pictures. They are invented. In your own workspace, you see your own name.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Decide how much notice you want, and how far ahead people may book. The practice workspace uses 60 minutes and 30 days.
- Know that **Save** on this screen saves every panel on it. Check each panel before you click.

## Steps

1. Open **Workspace** in the menu at the side of the screen. It is the eleventh and last icon, a building. The **Workspace** screen opens, with the words "Settings for the whole workspace".
2. Look at the **Time** panel (Figure 1). It has three settings:
   - **Default time zone** (marker 1) shows the zone here, UTC.
   - **Week starts on** (marker 2) shows the first day in calendars, here Monday.
   - **Time format** (marker 3) shows 12 hour or 24 hour, here 12 hour.

   To change one, click it and choose another value. A short line under each box says what it does. The next box explains the time zone.

   The time zone is always filled in. A new workspace starts with the zone Benchpress set up, or **Asia/Kolkata**. The practice workspace in the pictures uses UTC. If your people work in India and the box says something else, choose **Asia/Kolkata**. Leave the other two as they are if they suit you.

![Workspace screen, Time panel. 1 Default time zone, 2 Week starts on, 3 Time format.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/set-workspace-defaults-01-time.png)

*Figure 1. The Time panel.*

| Marker | What it is |
|---|---|
| 1 | **Default time zone**: decides what "today" is for a person who signs in but takes no bookings. Hosts and customers always use their own zone |
| 2 | **Week starts on**: the first day of the week on booking pages, in weekly hours and in weekly booking limits |
| 3 | **Time format**: **12 hour** or **24 hour**, for booking pages, emails to customers, and hosts who have not chosen their own |

> **Important.** Each host sets their own zone in their own settings. Your customers see times in their own zone. The **Default time zone** is only a fallback. It decides what "today" means on the **Dashboard**, in **Bookings** and in **Reports** for a person who signs in but takes no bookings. Pick the zone where most of your people work. It does not fill in a zone for a new person, and it does not set the zone of a booking page. See [How time zones work](How-time-zones-work).

3. Look at the **Booking rules** panel (Figure 2). It says "Defaults for new event types". **Minimum notice** (marker 1) is in minutes, here 60. **Booking window** (marker 2) is in days, here 30. A new event type starts with these two numbers. You can change them on each event type later.
4. Click **Save** (marker 3). Click it once. If you changed nothing, the values stay the same.

![Workspace screen, Booking rules panel. 1 Minimum notice, 2 Booking window, 3 Save.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/set-workspace-defaults-02-booking-rules.png)

*Figure 2. The Booking rules panel and Save.*

| Marker | What it is |
|---|---|
| 1 | **Minimum notice**: how many minutes before the start people can still book |
| 2 | **Booking window**: how many days ahead people can book |
| 3 | **Save**: click it once to keep the screen's values |

5. Look for the message **Workspace settings saved**. It shows for a short time. The screen keeps the values you set. Nothing is undone.

> **Tip.** The **Booking pages** panel at the bottom of the screen holds the privacy policy address, the consent text, the **Powered by** line and **Allowed websites**. See [Add your privacy policy and a consent box](Add-your-privacy-policy-and-a-consent-box). **Allowed websites** lists the websites that may show your booking page inside their own pages, one per line. Empty means no other site can. See [Put the booking page on your website](Put-the-booking-page-on-your-website).

The practice (demo) data is loaded and reset by Benchpress. You do not see a panel for it on this screen.

## What you should see

You see (Figure 2):

- **Minimum notice** and **Booking window** with the numbers you want,
- the message **Workspace settings saved** after you click **Save**.

Event types you made earlier keep their own numbers. Only new event types start from these two.

**Check yourself.** Reload the screen. Are your numbers still there? Then they are saved.

## If something goes wrong

**A message says "Not saved. Fix the highlighted fields."**

A box is empty or wrong, for example a number that is too small or not a number. Look for the box with red words, fix it, and click **Save** again.

**A message says "Choose a time zone."**

The **Default time zone** box is empty. Click it and choose a zone.

**You cannot find your time zone.**

Type the name of a city, region or country in the box. India time is listed as **Asia/Kolkata**. Typing `Calcutta` or `India` finds it too.

**You do not see Workspace in the menu.**

Only the person who runs the workspace sees **Workspace**.

If it still does not work, write to your Benchpress contact.

## What to do next

- [Add your logo and colours](Add-your-logo-and-colours)
- [Add your privacy policy and a consent box](Add-your-privacy-policy-and-a-consent-box)
- [How time zones work](How-time-zones-work)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
