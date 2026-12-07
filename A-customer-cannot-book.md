Use this page when a customer tells you that your booking link does not work, or shows a message instead of a booking. At the end, you know what the message means and what to change, or what to tell the customer.

**Who:** Hosts and the person who runs the workspace.

**Customers do not read this page.** A customer who sees a message reads the words on the screen. They can also open [Book a meeting (customer)](Book-a-meeting-customer).

> **In plain words.**
> - A *customer* is the person who books with you. This guide also calls them an invitee when the screen does.
> - A *private link* is the link in a customer's confirmation email. It lets that customer move or cancel one booking. The link in your email is private. Do not forward it.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## The messages, one by one

Ask the customer to read you the title of the message. Then find it in this list. Each block gives the cause, and the fix for you or for the customer.

**The screen says "Page not found".**

The words under it are: "This link is not valid, or it has expired. Check the address, or ask the person who sent it." The picture is the phone view (marker 1 in Figure 1). The link leads nowhere. One of these is the cause:

- the meeting type is switched off,
- the host is switched off,
- the link name was changed after you sent the link,
- the meeting type was deleted,
- a letter is missing from the link.

1. Open **Event types** and find the meeting type. A grey switch and the badge **Off** mean it is off. Click the switch to switch it on. See [Copy, switch off or delete an event type](Copy-switch-off-or-delete-an-event-type).
2. Open the meeting type, open the **Share** tab and click **Copy link**. Send that link again. A link name that was changed gives a new link. See [Preview and share your booking link](Preview-and-share-your-booking-link).
3. If a whole host link fails, ask the workspace admin to look in **People**. A person who is switched off has links that stop working. See [Switch a person off or on](Switch-a-person-off-or-on).

![Phone view of Page not found for a switched-off meeting type. 1 the message.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/help/a-customer-cannot-book-01-page-not-found.png)

*Figure 1. The message a customer sees when the meeting type is off.*

| Marker | What it is |
|---|---|
| 1 | **Page not found**: the link is not valid. Switch the meeting type on, or send the right link |

The same message shows for the private link in a customer's email. It stops working 7 days after the meeting ends. It also stops working after the booking is moved. The new link is in the "moved" email. See [Move a booking to another time (customer)](Move-a-booking-to-another-time-customer).

**The screen says "That time was just taken."**

Another customer booked the same time first, while this customer was typing. The screen shows these words as a title. Under it: "Please pick another time. Your answers are still here." Once someone books a time, nobody else can book it. Nothing is wrong with your settings.

1. Ask the customer to tap **Show other times**.
2. Ask the customer to choose another time. The name and the answers are still there.
3. Ask the customer to tap **Confirm** again.

**The screen says "Too many open bookings".**

The words under it are: "This email already has the most bookings we allow at once. Cancel one, or wait until one has passed." The meeting type allows only a set number of upcoming bookings for one email address. That number is **Open bookings per email**. The customer already has that many. In Figure 2, the number is 1, and the customer, Uma Limitson, tried to book a second time (marker 1).

![Booking page with the message Too many open bookings after a second try. 1 the message.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/help/a-customer-cannot-book-02-too-many-open.png)

*Figure 2. The message after a second booking with the same email.*

| Marker | What it is |
|---|---|
| 1 | **Too many open bookings**: this email has reached **Open bookings per email** |

1. If the customer wants a different time, they cancel the first booking, or move it. They use the private link in their email. See [Cancel a booking (customer)](Cancel-a-booking-customer).
2. If this customer may hold more bookings, open the meeting type and open **Availability and limits**. Type a larger number in **Open bookings per email** (up to 100). Click **Save**.
3. Ask the customer to try again.

See [Set notice, gaps and limits](Set-notice-gaps-and-limits).

**The screen says "That date is not open for booking".**

The words under it name your first and last month: "Demo Host Two takes bookings from December 2026 up to February 2027. Pick a date in that range." The time the customer chose is no longer inside what you offer. You changed **Minimum notice** or **Booking window (days ahead)** while the customer had the form open.

1. Ask the customer to tap **Show first open date**. The calendar opens on the first day with times.
2. Ask the customer to choose a time and tap **Confirm**.
3. If the first open day is too far away, change **Minimum notice** or **Booking window (days ahead)**. See [A time is missing from my booking page](A-time-is-missing-from-my-booking-page), causes 6 and 7.

**The screen says "Too many tries. Please wait a few minutes and try again."**

The line stands under the **Confirm** button. One visitor can make 20 bookings, 20 moves and 20 cancels an hour. After that the page waits. The same line shows when one email address has already booked the same host or team 5 times that day. Those limits stop people and programs that fill your calendar with fake bookings. If the whole page shows **Too many tries** with a **Try again** button instead, the customer was opening the page too often. The steps are the same.

1. Ask the customer to wait a few minutes.
2. Ask the customer to tap **Confirm** again (or **Try again**, if the page shows that button).
3. If you were testing the page yourself, stop. Wait an hour before you test again.

**The form says "Please complete the check, then confirm again."**

Your workspace has the bot check turned on: a small box right before **Confirm** that shows the customer is a person. The customer did not finish it, or it failed. Benchpress turns this check on or off for you.

1. Ask the customer to tick the check again and wait until it says they passed.
2. Ask the customer to tap **Confirm** again.
3. If the check never loads, the customer sees **The check could not load. Reload the page and try again.** Ask them to reload the page. If it keeps failing, write to your Benchpress contact.

**A customer booked a group session twice with the same email.**

The screen said **You are booked** both times, but only one seat was made. The first booking and its links stay. Nothing is wrong.

**A red message stands under a box on the form.**

The form asks for what is missing. The messages are:

- **Enter your name.** Under **Name**. Type the name.
- **Enter your email address.** Under **Email**. Type the address.
- **Enter an email address like name@example.com.** The address has no @ or no ending. Type it again.
- **This answer is needed.** Under a question that you marked as required. Type an answer. See [Ask questions before booking](Ask-questions-before-someone-books).

**The screen says "You are offline".**

The customer's internet connection is gone. The answers on the form are kept. The customer waits until the connection is back and taps **Confirm**.

**The customer sees times that you did not expect, or none.**

That is not a booking error. See [A time is missing from my booking page](A-time-is-missing-from-my-booking-page).

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [A time is missing from my booking page](A-time-is-missing-from-my-booking-page)
- [An email did not arrive](An-email-did-not-arrive)
- [Common questions](Common-questions)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
