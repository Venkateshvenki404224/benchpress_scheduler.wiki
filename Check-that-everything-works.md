Use this page once a week, or when a customer says an email did not arrive. At the end, you know that emails, reminders and calendars work, and you know what to do when a warning shows. Time needed: about 3 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin.

**If you are a host:** you do not see the **Health** panel. Warnings that are about you show on your **Dashboard**. Read the section "Warnings on the Dashboard" near the end of this page.

> **Quick version.** Open **Integrations** (step 1). Read the badge on the **Health** panel: **All good** or a number of problems (step 2). Read the five checks (step 3). For a check with a warning sign, do what it says or write to your Benchpress contact (steps 4 and 5).

> **In plain words.**
> - The *Health panel* is a short list of checks at the top of the **Integrations** screen. It shows if anything stops your booking emails, reminders or calendars.
> - *Background jobs* are the work Benchpress Scheduler does by itself while nobody is signed in: sending reminders, closing requests nobody answered, and marking meetings as done.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Co Consulting) are practice data. They are invented. In your own workspace, you see your own name.

Most of what the checks look at is set up by Benchpress: the email account, the background jobs and the web address in your emails. When a check shows a problem with one of them, write to your Benchpress contact. You do not need to fix it yourself.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Nothing on this page changes your workspace. You only read.

## Steps

1. Open **Integrations** in the menu at the side of the screen. It is the eighth icon from the top, a plug. The **Integrations** screen opens. The **Health** panel is at the top.
2. Look at the badge at the top right of the panel (marker 1 in Figure 1). **All good** in green means every check is fine. A yellow badge such as **1 problem** means one check needs you.
3. Read the five checks (marker 2). A green tick means the check is fine. A yellow warning sign means it has a problem. The table after Figure 1 says what each check means.

![Integrations screen with the Health panel at the top. 1 the badge All good, 2 the five checks, 3 the Activity log button.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/check-that-everything-works-01-health.png)

*Figure 1. The Health panel when everything works.*

| Marker | What it is |
|---|---|
| 1 | The badge: **All good**, or the number of problems |
| 2 | The five checks. A green tick means fine |
| 3 | **Activity log**: the list of every email and calendar step. See [Check what was sent, in the Activity log](Check-what-was-sent-in-the-Activity-log) |

On the practice workspace in the pictures, the first check says "Email: demo mode, emails are captured". The practice workspace keeps its emails and sends none. On your own workspace this check says **Email is set up**.

| Check | When it is fine | When it shows a problem | What you do |
|---|---|---|---|
| Email | **Email is set up** | **Email is not set up**. No confirmation or reminder can be sent | Write to your Benchpress contact. The waiting emails go out once email works |
| Background jobs | **Background jobs are running** | **Background jobs are off**, or **Background jobs are paused**. Reminders are not sent, unanswered requests do not expire and meetings are not marked done | Write to your Benchpress contact. A short pause can happen while Benchpress updates the app. If the line still says paused after an hour, write to them |
| Booking emails | **Booking emails are delivered** | A number of booking emails were not delivered in the last 7 days, or have waited more than an hour | Click **Open Activity log** on that line to see why. Then write to your Benchpress contact |
| Calendar connections | **Calendar connections work** | A number of hosts must connect their calendar again. Their names follow | Ask each named host to sign in to their calendar again (see "Warnings on the Dashboard") |
| Links in emails | **Links in emails use** and your booking address | **Links in emails point to** another address, and the grey sentence says "Ask your Benchpress contact to set the site's web address." The links in your emails may not open for your customers | Write to your Benchpress contact and copy the line into your message. Benchpress sets the address. You do not change anything yourself |

4. If a check shows a warning sign, read the grey sentence under it (marker 2 in Figure 2). It says what stops working and who can fix it. The picture shows background jobs that are off. When the sentence asks you to contact the people who run the system, that means Benchpress.
5. Write to your Benchpress contact. Copy the words of the warning into your message. See [Get help from Benchpress](Get-help-from-Benchpress).

![Health panel with one problem. 1 the badge 1 problem, 2 the check Background jobs are off with its grey sentence.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/check-that-everything-works-02-problem.png)

*Figure 2. The Health panel with one problem.*

| Marker | What it is |
|---|---|
| 1 | The badge: **1 problem** |
| 2 | The check with the problem, **Background jobs are off**, and what it means |

When background jobs run again after a stop, the waiting work is done in one go: requests nobody answered expire and finished meetings are marked done.

## What you should see

You see the **Health** panel with the badge **All good** and a green tick on each of the five checks (Figure 1).

**Check yourself.** Does the badge say **All good**? Then emails, reminders and calendars work. You are done.

## Warnings on the Dashboard

The same problems also show as coloured boxes at the top of the **Dashboard**, under **Get ready in four steps**. Each person sees only the boxes that are about them.

![Dashboard of the workspace admin with a warning. 1 the box Background jobs are off.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/check-that-everything-works-03-dashboard-warning.png)

*Figure 3. A warning on the admin's Dashboard.*

| Marker | What it is |
|---|---|
| 1 | The warning box **Background jobs are off**, with what it means |

| Box on the Dashboard | Who sees it | What you do |
|---|---|---|
| **Email is not set up** (red) | Everyone. The workspace admin reads **Write to your Benchpress contact**; a host reads **Ask the person who manages this site** | Write to your Benchpress contact. The waiting emails go out once email works |
| **Connect your Google account again** (or Zoho) | The host whose calendar stopped working | Click **Open Integrations** in the box. On your own Google or Zoho card, click **Sign in again** and sign in. The host also gets an email with the same title |
| A number of **booking emails were not delivered** | A host sees their own bookings. The admin sees all | A host asks the workspace admin. The admin clicks **Open Activity log** and writes to the Benchpress contact |
| A number of **hosts must connect their calendar again**, with their names | The workspace admin | Ask each named host to sign in again, as in the second row |
| **Background jobs are off**, or **Background jobs are paused** | The workspace admin | Write to your Benchpress contact |

While a host's calendar is not connected, people can book times when that host is busy, and new bookings are not added to the calendar. The booking links keep working. After the host signs in again, the bookings made in the meantime are added to the calendar.

## If something goes wrong

**The Health panel says "Could not load the health checks."**

1. Click **Try again** next to the message.
2. If it shows again, reload the page. Then write to your Benchpress contact.

**You do not see the Health panel.**

Only the workspace admin sees it. Sign in with the admin account. See [Who can do what](Who-can-do-what).

If it still does not work, write to your Benchpress contact.

## What to do next

- [Check what was sent, in the Activity log](Check-what-was-sent-in-the-Activity-log)
- [An email did not arrive](An-email-did-not-arrive)
- [See what is connected](See-what-is-connected)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-08.*
