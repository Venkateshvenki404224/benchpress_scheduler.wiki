Use this page when you want to know which emails Benchpress Scheduler sends, who gets each one, and what is in it. At the end, you know the kinds of email and the links and buttons each one holds. Time needed: about 5 minutes.

**Who:** Hosts and the workspace admin. Customers get the emails; you can show them this page when they ask what an email is.

This page has no steps. The pictures show emails sent in the practice workspace. Each picture is a copy of one email, shown by itself. In a real email, the address of the sender comes from the host or from your workspace.

> **In plain words.**
> - An *invitee* is the customer who books a time with you.
> - The *private links* **Reschedule** and **Cancel booking** in an email let one customer move or cancel their own booking. A new link is made when a booking moves.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the key under the picture.
> - The line **Demo data. Invented people and companies.** at the foot of each email picture is the practice workspace's own footer text (an *email footer*, set under **Branding**). Your own workspace shows your footer, or none. The names in the pictures (such as Demo Host One and Kavya Sampleton) are practice data. They are invented. In your own workspace, you see your own names.

## Which emails are sent

Emails are sent from your workspace, with your name, your logo and your colours. Near the end of each one is the line **Sent by** and your workspace name.

| Email | Who it is sent to | When it is sent | Subject starts with |
|---|---|---|---|
| Confirmation | The customer | A booking is made, or a host accepts a request | **Confirmed:** |
| New booking | The host | A customer makes a booking | **New booking:** |
| Request received | The customer | The customer asks for a time on an event type that **Needs my confirmation** | **Request received:** |
| Please answer | The host | The same request. The host reads it and answers it | **Please answer:** |
| Moved | The customer, and the host | A booking is moved to another time | **Moved:** |
| Request moved | The customer, and the host | A request that the host has not answered yet is moved to another time | **Request moved:** |
| Cancelled | The customer, and the host | A booking is cancelled, or a host declines a request | **Cancelled:** |
| Reminder | The customer, the host, or both | A reminder time that the host set on the event type | **Reminder:** |
| Connect again | The host | Google or Zoho stopped accepting the host's calendar connection | **Connect your Google account again** (or Zoho) |

A confirmation email always goes out. Reminders go out only when the host has added them. To set them up, see [Send reminder emails](Send-reminder-emails).

If an email is not there, see [An email did not arrive](An-email-did-not-arrive).

## The confirmation email

The customer gets this email after a booking. Figure 1 shows it.

![The confirmation email. 1 Subject line, 2 Join meeting, 3 Reschedule, 4 Cancel booking.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/reference/emails-people-receive-01-confirmation-mail.png)

*Figure 1. The confirmation email for Kavya Sampleton.*

| Marker | What it is |
|---|---|
| 1 | The subject line: **Confirmed:**, the event type, the host and the day |
| 2 | **Join meeting**: opens the video meeting. It is there only when the meeting has a video link |
| 3 | **Reschedule**: opens the **Your booking** screen. The customer clicks **Reschedule** there to pick another time |
| 4 | **Cancel booking**: opens the same **Your booking** screen. The customer clicks **Cancel booking** there to cancel |

The email holds four facts: **What**, **When**, **Who** and **Where**. The time is written with its time zone and its difference from GMT. In Figure 1 it is `Asia/Kolkata, GMT+5:30`, India time. A calendar invite is attached. The customer opens it to add the meeting to their calendar.

The real email also holds a line that prints the **Join meeting** address as text, in case the button does not work. The picture leaves out that line, and the meeting address under **Where**, so that no private link shows. Every line that prints a meeting or booking address is left out of the pictures in the same way.

The two links **Reschedule** and **Cancel booking** are private. They belong to this one booking. Do not post them. A link works until 7 days after the meeting ends.

## The moved email

When a booking moves, the customer gets a new email. Figure 2 shows it.

![The moved email. 1 Was row, 2 When row.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/reference/emails-people-receive-02-moved-mail.png)

*Figure 2. The email that says a meeting has moved.*

| Marker | What it is |
|---|---|
| 1 | **Was**: the old time, with a line through it |
| 2 | **When**: the new time |

The two links **Reschedule** and **Cancel booking** at the bottom of this email are new. The links in the first email stop working after the move. A new calendar invite is attached.

The host gets a **Moved:** email too. Its subject names the customer, for example `Moved: Kavya Sampleton changed Intro call (30 min) to Tue 8 Dec`.

## The email the host gets

The host gets a short email for each new booking. Figure 3 shows it.

![The host copy. 1 Open booking.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/reference/emails-people-receive-03-host-mail.png)

*Figure 3. The email to the host: New booking.*

| Marker | What it is |
|---|---|
| 1 | **Open booking**: opens the booking in the host app |

This email shows the customer's name and email address under **Invitee**.

The real host email also has a line, **If the button does not work, open this address**, and a link, **Open in Benchpress Scheduler**. The picture leaves them out, because they print the booking address.

## Requests, cancellations and reminders

These emails use the same layout as the three in Figures 1 to 3. This is what each one says. The names in bold are the headings inside each email.

- **Request received** goes to the customer. It says: "Thanks, name. Host name will confirm this time. You will get an email when they do." It holds the links **Reschedule** and **Cancel request**.
- **A booking needs your answer** goes to the host. It says who asked for which event type and day. The button is **Answer request**.
- **Meeting cancelled** goes to the customer. It says: "Your meeting with host name on day was cancelled." When the host wrote a reason, the email shows it after **Reason:**. The button is **Book another time**.
- **Booking cancelled** goes to the host. It says who cancelled the booking. The button is **Open booking**.
- When a host declines a request, the customer gets the **Meeting cancelled** email.
- When a host accepts a request, the customer gets the confirmation email in Figure 1.
- **Your request has moved** goes to the customer when a request that is still waiting moves to another time. It says: "Your request to host name has a new time. They still need to accept it. You will get an email when they do." It holds the links **Reschedule** and **Cancel request**, and no calendar invite yet. The host gets **A request was moved**, which says the request still needs an answer.

## The email when a calendar stops working

When Google or Zoho stops accepting a host's calendar connection, the host gets an email with the subject **Connect your Google account again** (or Zoho). It says that until the host connects again, people can book times when the host's calendar is busy, and new bookings do not appear in the calendar. The booking links keep working. The button is **Open Integrations**. See [Check that everything works](Check-that-everything-works).

For the times of reminders, see [Send reminder emails](Send-reminder-emails).

## Who the email comes from

The email to a customer is sent in the host's name. The email to a host comes from your workspace's own mailbox, under the name of that mailbox (in the practice workspace it is called Demo outbox). To send from your own mailbox, see [Connect Google Calendar, Meet and Gmail (with Benchpress)](Connect-Google-Calendar-Meet-and-Gmail-with-Benchpress).

## What to do next

- [Send reminder emails](Send-reminder-emails)
- [Move a booking to another time](Move-a-booking-to-another-time-customer)
- [Cancel a booking as a customer](Cancel-a-booking-customer)
- [Words used in this guide](Words-used-in-this-guide)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
