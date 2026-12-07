Use this page when you write to a customer you already know and want to save them typing. At the end, you have a link that already holds the customer's name and email, and can open on a day you choose. Time needed: about 5 minutes.

**Who:** Hosts, that is, anyone who takes bookings (consultants, salespeople, support staff).

> **Quick version.** Copy your booking link (see [Preview and share your booking link](Preview-and-share-your-booking-link)). Type `?name=` and the customer's name, then `&email=` and the email, then `&date=` and the day (steps 1 to 5). Open the link yourself to check it (steps 6 to 8). Do not click **Confirm**. Send the link (step 9). The Steps section shows each screen.

> **In plain words.**
> - A *filled-in link* is your booking link with extra words added at the end. The extra words hold the customer's details. The booking page reads them and fills the boxes.
> - Nothing is booked by opening the link. The customer still chooses a time and clicks **Confirm**.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The names in the pictures (such as Demo Host Two) are practice data. They are invented. In your own workspace, you see your own names.
> - The customer in the pictures, Anil Sampleson, is invented. The email `anil.sampleson@example.com` is not real. Use your own customer's details.

## Before you begin

- Have your booking link copied. See [Preview and share your booking link](Preview-and-share-your-booking-link). This page uses "Tax review (30 min)".
- Have the customer's name, their email, and the day you want, ready.
- Open a place where you can type, such as a note or an email draft. You build the link there.

## Steps

The link is made of parts that you add one after the other. Each part starts with a sign. There are no spaces in the link.

1. Paste your booking link into your note (press **Ctrl+V**, on a Mac **Command+V**). It ends with the name of the meeting type, for example `tax-review`.
2. Type `?name=` straight after the link. The sign `?` starts the extra words.
3. Type the customer's name straight after it. Write `%20` where there is a space. For Anil Sampleson, type `Anil%20Sampleson`.
4. Type `&email=` and then the customer's email, `anil.sampleson@example.com`. The sign `&` joins one extra part to the next.
5. Type `&date=` and then the day as year, month, day with a dash between: `2026-12-09` is 9 December 2026. The customer's page then opens on that day.

   > **Tip.** The day is optional. Leave out `&date=` and the page opens on the first day with free times.

The end of your link now reads like this:

```
...tax-review?name=Anil%20Sampleson&email=anil.sampleson@example.com&date=2026-12-09
```

6. Open the link in a new tab of your browser. The page opens on the day you chose (Figure 1). The calendar (marker 1) shows that day in dark green. The free times (marker 2) are the times of that day.
7. Click a time, for example **2:30 PM**. The details form opens (Figure 2).
8. Look at the form. The **Name** box (marker 1) and the **Email** box (marker 2) are already filled with Anil Sampleson and `anil.sampleson@example.com`. Check the spelling.

   > **Warning.** Stop here. Do not click **Confirm**. A click on **Confirm** makes a real booking.

9. Close the tab. Copy the whole link from your note and send it to the customer, in an email or a message.

![Booking page opened on Wednesday 9 December. 1 the calendar with 9 chosen, 2 the free times of that day.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/send-a-link-with-details-filled-in-01-date-chosen.png)

*Figure 1. The page opens on the day in the link. Wednesday 9 is dark green. Monday 7, with the dark outline, is today.*

| Marker | What it is |
|---|---|
| 1 | The calendar. The day from `&date=`, Wednesday 9, is chosen |
| 2 | **Times on Wed 9 Dec**: the free times of that day. Your customer clicks one |

![Details form with the name and email filled. 1 the Name box, 2 the Email box.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/send-a-link-with-details-filled-in-02-form-filled.png)

*Figure 2. The form after a time is chosen. The name and the email are already there.*

| Marker | What it is |
|---|---|
| 1 | **Name**: filled with `Anil Sampleson` from the link |
| 2 | **Email**: filled with `anil.sampleson@example.com` from the link |

*About the other box.* The form also shows **Company name**. This is a question of the meeting type. Your customer types the answer. The link does not fill it.

## What you should see

- The page opens on the day you chose.
- After you click a time, the **Name** and **Email** boxes hold the customer's details.
- No booking exists until the customer clicks **Confirm**.

**Check yourself.** Does the day in the calendar match the day you typed after `&date=`? Then the link is right.

## What your customer sees

Your customer opens the link and sees the page of Figure 1. They choose a time. The form already holds their name and email. They check both, answer any questions, and click **Confirm**. They can still change the name or the email. See [What your customer sees](What-your-customer-sees). Once someone books a time, nobody else can book it.

## If something goes wrong

**The page opens on a different day.**

The day you typed may have no free times, may be in the past, or may be written wrongly. The page then opens on the first day with free times. Check that the day has the form `2026-12-09`, and that the day has free times on the booking page.

**The name or the email is not filled.**

1. Check that `?name=` comes first and that each later part starts with `&`.
2. Check that there is no space in the link. Write `%20` for a space.
3. Open the link again.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Preview and share your booking link](Preview-and-share-your-booking-link)
- [What your customer sees](What-your-customer-sees)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
