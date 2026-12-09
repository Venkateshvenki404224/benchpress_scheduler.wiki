Use this page when a customer says they got no email from you, when you got no email about a booking, or when a reminder did not go out. At the end, you know the likely cause and who fixes it.

**Who:** Hosts, team managers and the person who runs the workspace.

**If you run the workspace:** cause 4 and cause 5 are yours to check. They are marked. The **Health** panel on **Integrations** shows most of them at a glance. See [Check that everything works](Check-that-everything-works).

This page has no pictures. It names the words you see on the screen in bold.

> **In plain words.**
> - A *confirmation* is the email a customer gets after they book. It holds the day and time and the links to move or cancel. See [The emails people receive](The-emails-people-receive).
> - A *reminder* is an email sent before a meeting, only when the host added it to the meeting type.
> - Emails are *sent* by Benchpress Scheduler. After that, the customer's own mail service decides where they go. Benchpress Scheduler cannot see the customer's inbox.

## Start here: look at the booking

1. Open **Bookings** in the menu at the side of the screen.
2. Find the booking and click the date of the booking. The details open at the side. See [Read a booking's details](Read-a-bookings-details).
3. Read the customer's email address under **INVITEE**. Check every letter against the address your customer gave you.
4. Go through the list of causes, from 1 to 8. The first one that fits is the one to fix.

## The causes, in order

**1. The address was typed wrongly.**

The confirmation goes to the address typed in the booking form. A missing letter or a wrong ending means it goes to the wrong place, or nowhere.

1. Open the booking and read the address under **INVITEE**.
2. If it is wrong, ask your customer to book again with the right address. Cancel the first booking if you do not want it. See [Cancel a booking (host)](Cancel-a-booking-host).

**2. The email is in the customer's junk or spam folder.**

This is the most common cause. A mail service sometimes puts a first email from a new sender in the junk folder.

1. Ask your customer to look in the junk or spam folder and to search for the name of your workspace or the word **Confirmed**.
2. If they find it, ask them to mark it as not junk, so the next ones are not hidden.

**3. The email has not come yet.**

Emails are sent soon after the booking. A customer's mail service can take longer to show one.

1. Wait about ten minutes.
2. Ask your customer to look again, then go to cause 2.

**4. The workspace is not set up to send email.** *The workspace admin checks this.*

Open the **Dashboard**. If email cannot be sent, a red box at the top of the screen says **Email is not set up**. If emails were refused, a box says how many **booking emails were not delivered** in the last 7 days. Under it the screen says that confirmations and reminders cannot be sent until an outgoing email account is added. The workspace admin also reads **Write to your Benchpress contact**. A person who is not an admin reads **Ask the person who manages this site.**

1. Look at the top of the **Dashboard** for the red box.
2. If it is there, write down the words in it.
3. Ask your Benchpress contact to set up the sending of email for your workspace. See [Get help from Benchpress](Get-help-from-Benchpress).

The booking itself is still kept. Your customer still sees the confirmation on the screen. Only the email is missing.

**5. The step shows as Sending, Skipped or Failed in the log.** *The workspace admin checks this.*

The **Activity log** lists every email that Benchpress Scheduler sent for a booking.

1. Open **Integrations** and click **Activity log**.
2. Choose **Email** in the **Provider** box.
3. Look at the **When** column to find the rows of your booking. Newest rows come first. The **Booking** column shows the number of the booking.
4. Read the **Status** and the **Reason**. **Sent** means the mail service took the email. **Sending** means it is still on its way; if it stays like that for more than an hour, something is wrong. **Skipped** means it was not sent on purpose, and the **Reason** says why. **Failed** means the mail service refused it, and the **Reason** gives its answer. Write down the **Reason**.
5. Once the email account works again, click **Retry** on a **Failed** row to send it again.

See [Check what was sent, in the Activity log](Check-what-was-sent-in-the-Activity-log). Send the number from the **Booking** column and the **Reason** to your Benchpress contact.

**6. The booking is only a request.**

On a meeting type that needs your confirmation, the customer first gets **Request received**. The confirmation comes only after you accept. If you have not answered yet, no confirmation is sent.

1. Open **Bookings** and open the **Pending** tab.
2. If the request is there, click **Accept** or **Decline**. The customer is sent an email either way.

See [Accept or decline a booking request](Accept-or-decline-a-booking-request).

**7. A reminder did not go out.**

Reminders are sent only when you added them to the meeting type, and only at the times you chose: 1 day, 2 hours, 1 hour or 30 minutes before.

1. Open **Event types** and open your meeting type.
2. Scroll down the **Details** tab to **Reminders**. A line says **No reminders. Confirmation emails are always sent.** when you have none.
3. Click **Add reminder**, choose the time and who gets it, and click **Save**.

See [Send reminder emails](Send-reminder-emails).

**8. The customer used an old link after a move.**

When a booking moves, the customer gets a new email with new **Reschedule** and **Cancel booking** links. The links in the first email stop working. Ask your customer to use the newest email. See [Move a booking to another time (host)](Move-a-booking-to-another-time-host).

## Not on the list

**You did not get the email about a new booking.**

The host gets a **New booking:** email at the address the host signs in with. The person who runs the workspace can see it on **People**. Look in your junk folder too. See [Set up your profile, time zone and clock](Set-up-your-profile-time-zone-and-clock).

**Your customer lost the email.**

The customer's private links are only in that email. The link in your email is private. Do not forward it. Ask your customer to search their mail for **Confirmed:**. You can also see the booking, and move or cancel it for them, from **Bookings**.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [The emails people receive](The-emails-people-receive)
- [A customer cannot book](A-customer-cannot-book)
- [Common questions](Common-questions)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-08.*
