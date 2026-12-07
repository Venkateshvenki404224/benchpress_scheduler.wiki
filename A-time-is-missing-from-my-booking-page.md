Use this page when a time you expect is not on your booking page, or when a whole day or month has no times. At the end, you know which setting hides the time and how to change it. Time needed: about 5 minutes.

**Who:** Hosts, team managers and the person who runs the workspace.

**If you run the workspace:** two causes, 2 and 3 in the list, are yours to fix. They are marked.

> **In plain words.**
> - A *booking page* is the page your customer opens from your link. It shows a calendar and the times you offer.
> - A *meeting type* is one kind of meeting that people can book with you. This page also calls it an event type, as the menu does.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Start here: look at your booking page

1. Open **Event types** in the menu at the side of the screen. Click the button with three dots on your meeting type. Click **Preview**. Your booking page opens in a new tab. See [Preview and share your booking link](Preview-and-share-your-booking-link).
2. Look at the calendar. A day with times has a green tint. A grey day has no times.
3. If the whole month is grey, a message says **No times this month** (marker 1 in Figure 1). Click **Next month** (marker 2) to look at the next month.

![Booking page with a grey December and the message No times this month. 1 the message, 2 Next month.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/help/a-time-is-missing-01-no-times.png)

*Figure 1. A month with no free times, on a practice meeting type with a very long minimum notice (not one of the meeting types on other pages). Read marker 1 only: the list of times at the right already belongs to the first open day in the next month, 4 January, and is not part of the problem.*

| Marker | What it is |
|---|---|
| 1 | **No times this month**: no day of this month can be booked |
| 2 | **Next month**: click it to look at the next month |

4. Go through the list of causes, from 1 to 12. The list follows the order in which Benchpress Scheduler checks a time. The first cause that fits is the one to fix. Then look at your booking page again.

## The causes, in order

**1. The meeting type is switched off.**

Your customer does not see an empty calendar. The page says **Page not found**. See [A customer cannot book](A-customer-cannot-book).

1. Open **Event types**.
2. Find the switch on the card of your meeting type. A grey switch and the badge **Off** mean it is off.
3. Click the switch. A message says that the meeting type is on.

See [Copy, switch off or delete an event type](Copy-switch-off-or-delete-an-event-type).

**2. The meeting type has no host.** *If you run a team.*

A team link needs at least one host. Without a host there are no times.

1. Open the meeting type and open the **Team** tab.
2. Click the **Add host** box and add the people who take the bookings.
3. Click **Save**.

See [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin).

**3. The host is switched off.** *The workspace admin fixes this.*

A host who is switched off in **People** has no times. Their links show **Page not found**.

1. Sign in as the workspace admin and open **People**.
2. Find the person. An orange **Off** label stands next to the name.
3. Click the grey switch to switch the person on.

See [Switch a person off or on](Switch-a-person-off-or-on).

**4. The hours the meeting type uses are empty.**

The meeting type uses a schedule, the **Working hours (default)** or a second set of hours. A schedule with no open hours gives no times.

1. Open **Availability**.
2. Turn on the switch of each day you work and set the hours.
3. Click **Save**.

See [Set your weekly hours](Set-your-weekly-hours) and [Keep a second set of hours](Keep-a-second-set-of-hours).

**5. The time is outside your weekly hours, or you closed the day.**

Times appear only inside your weekly hours. A day you closed, or a day with other hours, follows that rule instead. A lunch break also removes times.

1. Open **Availability**.
2. Look at the weekly hours and at the list of days you changed.
3. Change the hours, or take the closed day out of the list.

See [Set your weekly hours](Set-your-weekly-hours), [Add a lunch break or split your day](Add-a-lunch-break-or-split-your-day), [Give one day different hours](Give-one-day-different-hours) and [Close a day or take time off](Close-a-day-or-take-time-off).

**6. The time is sooner than the minimum notice.**

**Minimum notice** is how long before a meeting starts that people can still book it. With a notice of 4 hours, nothing earlier than 4 hours from now is offered. A long notice can empty a whole month, as in Figure 1.

1. Open the meeting type and open **Availability and limits**.
2. Look at **Minimum notice** and its unit.
3. Type a shorter notice and click **Save**.

See [Set notice, gaps and limits](Set-notice-gaps-and-limits).

**7. The day is beyond the booking window.**

The **Booking window (days ahead)** says how far ahead people can book. A day after it is grey, and the arrow for the next month stops working.

1. Open the meeting type and open **Availability and limits**.
2. Look at **Booking window (days ahead)**. The line under the box says "Up to 30 days ahead", or the number you set.
3. Type a larger number (up to 730) and click **Save**.

**8. The daily or weekly limit is reached.**

When a day has as many bookings as **Daily limit**, the rest of that day has no times. **Weekly limit** does the same for the week. The times return when a booking is moved or cancelled, or when the day or week has passed.

1. Open the meeting type and open **Availability and limits**.
2. Look at **Daily limit** and **Weekly limit**.
3. Type a larger number, or leave the box empty for no limit, and click **Save**.

**9. A group session has no seats left.**

A time of a group session leaves the page when every seat is taken.

1. Open the meeting type and open **Availability and limits**.
2. Look at the **Seats** box.
3. Type a larger number and click **Save**.

See [Run a group session with several seats](Run-a-group-session-with-several-seats).

**10. You already have a booking at that time.**

A booking on any of your meeting types takes the time on all of them. The gaps (**Buffer before** and **Buffer after**) also count. Once someone books a time, nobody else can book it.

1. Open **Bookings** and look at the booking at that time.
2. Open **Availability and limits** of your meeting type and look at **Buffer before** and **Buffer after**.
3. Choose a shorter gap, or move or cancel the booking, if you want the time back.

See [See your bookings](See-your-bookings), [Move a booking to another time](Move-a-booking-to-another-time-host) and [Cancel a booking](Cancel-a-booking-host).

**11. A team link of the kind Collective: one of the hosts is not free.**

A collective meeting needs every host on the list. One host who is busy removes the time.

1. Open the meeting type and open the **Team** tab.
2. Look at the hosts in the list. Ask each one to check their own hours and bookings with this page.
3. Take a host out of the list if the meeting does not need them. Click **Save**.

See [Have several hosts join the same meeting](Have-several-hosts-join-the-same-meeting).

**12. A team link of the kind Round robin: no host who rotates is free.**

A round robin meeting needs at least one host with the role **Rotates** to be free at that time.

1. Open the meeting type and open the **Team** tab.
2. Look at the role of each host. A host with **Rotates** takes turns with the others.
3. Add a host, or ask a host to open their hours. Click **Save**.

See [Choose who gets the next booking](Choose-who-gets-the-next-booking).

## Not on the list

**You are busy in your Google or Zoho calendar, and the time is still offered.**

Whether your own calendar blocks times on your booking page depends on the calendar being connected. See [Block times from your own calendar](Block-times-from-your-own-calendar).

**Your customer sees the time at a different hour than you do.**

Each person sees times in their own time zone. A time zone is the clock of a place. See [See times in your own time zone](See-times-in-your-own-time-zone).

**Your customer can see the time but cannot book it.**

**Open bookings per email** does not hide times. It stops a booking when you press **Confirm**. See [A customer cannot book](A-customer-cannot-book).

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [A customer cannot book](A-customer-cannot-book)
- [Set notice, gaps and limits](Set-notice-gaps-and-limits)
- [Common questions](Common-questions)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
