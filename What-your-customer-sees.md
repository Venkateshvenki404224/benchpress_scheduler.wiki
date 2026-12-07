Use this page after you make an event type. It shows what your customer sees on a phone when they open your link, and it gives you a message to send with the link. You can forward this page to a customer who asks "how does this work?". Time needed: 3 minutes.

**Who:** Hosts, who want to know what their customers see. Customers can read it too.

> **Quick version.** The customer opens your link (step 1), taps a day (step 2), checks the time zone (step 3), taps a time (step 4), types a name and an email, and taps **Confirm** (step 7).

> **In plain words.**
> - A *time zone* is the clock a region uses. London and India are in different time zones, so the same meeting shows as different clock times.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The names in the pictures (such as Demo Host Two) and the booking page, "Demo Co", are practice data. They are invented. In your own workspace, your customer sees your own name and logo.

## Before you begin

- You made an event type and copied its link. See [Create your first event type](Create-your-first-event-type).
- You set your weekly hours, or the page shows no times. See [Set your weekly hours](Set-your-weekly-hours).

## Send the link with this message

Paste this under your link:

> Hello, here is the link to book our meeting: (paste your link). Pick a time that suits you. Check that the time zone shown is yours. After you book, you get an email. To move or cancel the meeting, use the link in that email.

## Steps

Your customer does not sign in. The page opens on a phone or a laptop.

1. The customer opens your link. Figure 1 shows the page. The top (marker 1) shows your name, the title, the length and the place. **Jitsi video** is an online video call.
2. The customer taps a green day (marker 2).
3. The customer checks the **time zone line** (marker 3). The page takes it from the customer's phone, so a customer in London sees London time. The **12h / 24h** switch only changes how the clock is written (9:00 PM or 21:00). It does not change the time. If the zone is wrong, the customer taps **Change** (marker 4), as in the part "If the zone is wrong" further down this page.
4. The customer taps a free time (marker 5).

![Booking page on a phone, London time zone, 7 December chosen. 1 name and title, 2 day, 3 time zone, 4 Change, 5 free times.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/create-your-first-event-type-05-customer-phone.png)

*Figure 1. Your booking page on a phone.*

| Marker | What it is |
|---|---|
| 1 | Your name, the title, and the length and place: `30 min · Jitsi video` |
| 2 | The day the customer chose, Monday 7, in dark green. This picture was taken on Monday 7, so the chosen day is also today. Days they can book are light green |
| 3 | **The time zone line.** The times are shown in this zone. The small **12h / 24h** switch only changes the way the time is written |
| 4 | **Change**: the customer picks another time zone here (Figure 2) |
| 5 | The free times for the chosen day, in the customer's time zone |

**Why the times may look odd to you.** The times follow the customer's time zone, not yours. A host in London who works 9:00 to 17:00 shows those hours to a London customer. To a customer in India the same free times look like the afternoon or evening. A gap in the times is either a break in the host's day or a time that is already booked. In Figure 1, the gap between 12:30 PM and 2:00 PM is a break. A time that is already booked is missing from the list in the same way.

### If the zone is wrong

5. The customer taps **Change** (marker 4 in Figure 1). A search box opens (marker 1 in Figure 2). **Cancel** next to the box closes the picker and keeps the old zone.
6. The customer types a city or country, for example `Kolkata`, and taps the zone in the list (marker 2). The list shows one line for India time, **GMT+5:30 · India · Asia/Calcutta**. Asia/Calcutta is an older name for the same zone. The times change at once. Nothing is saved or sent.

![Time zone picker open on a phone. 1 the search box with Kolkata typed, 2 the India time choice.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/create-your-first-event-type-08-change-zone.png)

*Figure 2. The time zone picker after Change, with Kolkata typed. India time is already ticked.*

| Marker | What it is |
|---|---|
| 1 | The search box. Type the city |
| 2 | The choice to tap: the line **GMT+5:30 · India · Asia/Calcutta**, India time |

### Book the time

7. After the customer taps a time, the page asks for their name and email (Figure 3). They type both and tap **Confirm**. Nothing is booked until then. If you added questions to the meeting type, they show between **Email** and **Confirm**. In Figure 3 the practice meeting asks **Company name**. It is the box under **Email**, and it has no marker. See [Ask questions before booking](Ask-questions-before-someone-books).

![The details step on a phone. 1 the chosen day and time, 2 the Name box, 3 the Email box, 4 the Confirm button.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/create-your-first-event-type-06-customer-form.png)

*Figure 3. The step after the customer picks a time.*

| Marker | What it is |
|---|---|
| 1 | The day, time and time zone the customer chose |
| 2 | **Name**: the customer types their name |
| 3 | **Email**: the confirmation goes here |
| 4 | **Confirm**: books the meeting |

8. The screen says **You are booked** (Figure 4).

![The You are booked screen on a phone. 1 the message, 2 the day and time, 3 Join meeting, 4 Add to calendar.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/create-your-first-event-type-09-booked.png)

*Figure 4. The confirmation screen.*

| Marker | What it is |
|---|---|
| 1 | **You are booked**: the booking is made. The confirmation email goes to the address typed |
| 2 | The day and time, in the customer's time zone |
| 3 | **Join meeting**: opens the video call when it is time |
| 4 | **Add to calendar**: puts the meeting in the customer's own calendar |

## What you should see

- The customer sees **You are booked** and an email is sent to them.
- You see the booking in **Bookings**. See [See your bookings](See-your-bookings).
- If you turned on **Needs my confirmation**, the customer taps **Request booking** and sees **Request sent**. They get an email when you answer.

## Move or cancel

The confirmation email has two links, **Reschedule** and **Cancel booking**. Both open the customer's own page for this booking. Tell your customers to keep that email. When a customer moves the meeting, the new time replaces the old one and the old time is free for others again. The emails that follow show the old time as well as the new one. See [Move a booking to another time (customer)](Move-a-booking-to-another-time-customer) and [Cancel a booking (customer)](Cancel-a-booking-customer).

## If something goes wrong

**The customer sees no times.** You have not set the hours when people can book you. See [Set your weekly hours](Set-your-weekly-hours).

**The customer sees "Page not found".** The event type is switched off. Open **Event types** and switch the card to **On**.

**The customer says the times look strange.** Ask which time zone the page shows. If it is not theirs, they tap **Change** and pick theirs (Figure 2).

## What to do next

- [Create your first event type](Create-your-first-event-type)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
