Use this page when you want to know whether a booking's email, calendar entry, meeting, customer record or webhook message was sent, and why a step was skipped. At the end, you can read every row of the log. Time needed: about 4 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin.

> **Quick version.** Open **Integrations** (step 1). Click **Activity log** (step 2). Narrow the list with **Provider** (step 3) and **Status** (step 4). Read a **Skipped** row and its reason (step 5). Click **Refresh** to see new rows (step 6). You change nothing.

> **In plain words.**
> - The *Integration log* is a list. It holds one row for each step Benchpress Scheduler took, or chose not to take, after a booking.
> - A *provider* is the kind of step: **Google**, **Zoho**, **Webhooks** or **Email**.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Co Consulting) are practice data on most pictures. They are invented. In your own workspace, you see your own name.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Know that this page only looks. Nothing on it changes your workspace.

## Steps

1. Open **Integrations** in the menu at the side of the screen. It is the eighth icon from the top, a plug.
2. Click **Activity log** (marker 1 in Figure 1) at the top right. The **Integration log** opens.

![Integrations screen. 1 Activity log button at the top right.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/check-the-integration-log-01-open-log.png)

*Figure 1. The Activity log button.*

| Marker | What it is |
|---|---|
| 1 | **Activity log**: click it to open the log (step 2) |

3. Click the **Provider** box (marker 1 in Figure 2). It says **All providers**. Choose one kind of step to see only those rows, such as **Webhooks**.
4. Click the **Status** box (marker 2). It says **All statuses**. Choose one status, such as **Sent**, **Skipped** or **Failed**, to see only those rows. To see the rows of one booking, type its number in the **Booking** box.
5. Find a row with the status **Skipped** (marker 3). Read the **Reason** at the right of the row. In the picture it says "Zoho not connected": Benchpress did not send the booking to Zoho because Zoho is not linked to this workspace yet. A **Skipped** row is not a fault. It means the step was not needed or not possible.
6. Click **Refresh** (marker 4) to load the newest rows.

![Integration log. 1 Provider filter, 2 Status filter, 3 a Skipped row with its reason, 4 Refresh.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/check-the-integration-log-02-log.png)

*Figure 2. The Integration log with its filters and a Skipped row.*

| Marker | What it is |
|---|---|
| 1 | **Provider**: choose which kind of step to show (step 3) |
| 2 | **Status**: choose **Sent**, **Skipped** or another status (step 4) |
| 3 | A **Skipped** row: the **Reason** column says why (step 5) |
| 4 | **Refresh**: click it to load the newest rows (step 6) |

## What you should see

You see a list with the columns **Booking**, **Provider**, **Status**, **When** and **Reason**. The **When** column tells you how long ago each step happened. The picture leaves it out, so that it shows no time (Figure 2). Newest rows come first. A row that says **Sent** went out. A row that says **Skipped** did not go out, and its **Reason** tells you why.

**Check yourself.** Pick a booking you know. Type its number in the **Booking** box. Do you see its **Email** row with the status **Sent**? Then the customer's email was handed on.

## If something goes wrong

**The list is empty.**

No steps have happened yet, or your filters match nothing. The screen says "Nothing matches these filters". Set **Provider** and **Status** back to **All providers** and **All statuses**.

**A row says Failed.**

The step was tried and did not work. Write down the **Booking**, the **Provider** and the **Reason**. Send them to your Benchpress contact.

If it still does not work, ask your Benchpress contact.

## What to do next

- [Send booking news to another system (webhooks)](Send-booking-news-to-another-system-webhooks)
- [See what is connected](See-what-is-connected)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
