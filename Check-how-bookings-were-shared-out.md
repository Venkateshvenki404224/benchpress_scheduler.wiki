Use this page when a host asks "why did I get that booking?" or "why did Demo Host Two get none?". At the end, you can read how many bookings each host got in the last 30 days and say which rule decides who gets the next one. Time needed: about 5 minutes.

**Who:** Team managers, that is, a host who is marked as the manager of a team. Hosts who are members can open the same page and read it too.

> **Quick version.** Open **Teams** (step 1) and click your team's card (step 2). Find **Bookings per host, last 30 days** (step 3). Read **Host**, **Priority** and **Weight**, and **Bookings** (steps 4 to 6). Click **Refresh** to load new bookings (step 7). Read the rule under the table (step 8). Use it to answer the question (step 9). You change nothing.

> **In plain words.**
> - *Round robin* means one team link gives each booking to one free host of the team, by a written rule, so the work is shared.
> - *Priority* says which hosts come first: **High**, **Medium** or **Low**.
> - *Weight* is a number that says how big a share a host should get. A host with weight 200 should get about twice as many bookings as a host with weight 100.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Three) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Know that the table counts only bookings that came through the team's round robin links. A booking that a host got through a personal link is not counted here.
- Know which bookings count. A booking counts if it is waiting for acceptance (**Pending**), **Confirmed**, held (**Completed**) or marked **No-show**, and if it was made in the last 30 days. The date that counts is the day the customer booked, not the day of the meeting. Cancelled, declined and expired bookings do not count.

## Steps

1. Find **Teams** in the menu at the side of the screen. It is the sixth icon from the top, two people. Hold the mouse over an icon to see its name. Click it. The **Teams** screen opens.
2. Click the card of your team, **Demo Sales**. The page of the team opens.
3. Find the panel **Bookings per host, last 30 days**. It is next to the **Members** panel. Figure 1 is a close-up of that right-hand panel.
4. Look at a name in the **Host** column (marker 1 in Figure 1). The column lists every member of the team, also a member who has had no bookings.
5. Look at **Priority** (marker 2). The **Weight** is the next column. Each host has a priority and a weight. In the practice data every host is **Medium** with weight **100**. Leave them. To change them, see [Choose who gets the next booking](Choose-who-gets-the-next-booking).
6. Look at the number in the **Bookings** column (marker 3). It is the number of bookings this host got in the last 30 days. In Figure 1, Demo Host One got **6**, Demo Host Three got **5** and Demo Host Two got **0**.
7. Click **Refresh** (marker 4) if a customer has booked a moment ago. The numbers load again.

![Bookings per host panel of Demo Sales. 1 Host, 2 Priority and Weight, 3 Bookings, 4 Refresh, 5 The rule under the table.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/check-how-bookings-were-shared-01-counts.png)

*Figure 1. The panel Bookings per host, last 30 days.*

| Marker | What it is |
|---|---|
| 1 | **Host**: a team member's name. Each member has a row |
| 2 | **Priority** of that host. **Weight**, the next column, steers who is chosen together with it |
| 3 | **Bookings**: the bookings given to this host in the last 30 days |
| 4 | **Refresh**: click it to load the newest numbers (step 7) |
| 5 | The rule. It starts "Who gets the meeting". Read it with the four steps in the next section |

8. Read the text under the table (marker 5 in Figure 1). It is the rule, in the screen's own words. The next section says it in plain steps.
9. Use the rule to answer the question. Look at **Priority** first, then at **Bookings** and **Weight**.

## The rule in plain words

When a customer picks a time on your team's link, Benchpress goes through these four steps:

1. **Only free hosts count.** A host who is busy at that time, or who is not working, is left out.
2. **The highest priority wins.** If one free host is **High** and the others are **Medium**, the **High** host gets the booking.
3. **Then the host with the fewest bookings for their weight.** For each host, Benchpress takes the bookings of this event type made in the last 30 days (only the kinds that count, see Before you begin) and divides the number by the host's weight. The lowest result wins. With equal weights, this is the host with the fewest bookings.
4. **Then the host who was booked longest ago.**

If two hosts are still equal after all four steps, the screen says "A tie after that is a random pick." That is the only time Benchpress picks without a rule.

Benchpress looks at the past, not at a fixed order. A host who is behind can therefore get two or more bookings in a row, until the numbers are level again. That is the rule working, not a fault. Example: Demo Host Two has 0 bookings and the others have 6 and 5. The next several customers who book at times when Demo Host Two is free all go to Demo Host Two, because after each booking that host still has the lowest count. Only when the counts are close do the hosts alternate.

> **Important.** The table adds up every round robin event type of the team. The rule that picks a host counts only the one event type the customer is booking. If your team has more than one round robin event type, a host on **0** in the table does not necessarily get the next booking of every event type. Look at the table to see the overall picture, and at the event type to see what the rule will do.

Example from Figure 1: all three hosts are **Medium** with weight **100**. If all three are free, Demo Host Two has the fewest bookings (0), so the next booking goes to Demo Host Two. If Demo Host Two is busy at that time, the choice is between Demo Host One (6) and Demo Host Three (5), and Demo Host Three gets it.

> **Tip.** If your team works in different countries, remember that each host's weekly hours are set in that host's own time zone, and customers see times in their own zone. A host in New York can be free at a time that is evening for a customer in India. See [How time zones work](How-time-zones-work).

> **Tip.** A host who is not free at the time a customer chose cannot get that booking. This is the most common answer to "why did I not get it?".

## What you should see

You see the panel **Bookings per host, last 30 days** (Figure 1) with:

- one row for each team member (marker 1),
- the priority and weight of each host (marker 2),
- the number of bookings of each host (marker 3),
- the rule in words under the table (marker 5).

**Check yourself.** Pick one host. Can you say why that host has the number in **Bookings**, using priority first and then the fewest bookings? Then you have understood the rule.

## If something goes wrong

**The screen says "No hosts to count yet."**

The team has no members yet. See [Change who is in your team](Change-who-is-in-your-team).

**A host has 0 bookings but is free all day.**

The host may not be free when customers choose times, or another free host has a higher priority. Check the host's hours in **Availability**. Then click **Refresh** to load the newest numbers.

**The numbers do not match the bookings I see in Bookings.**

The table counts only round robin bookings of the team, only the last 30 days and not cancelled ones. For all bookings, see [See your team's bookings and numbers](See-your-teams-bookings-and-numbers).

The **By host** table in **Reports** shows other numbers for the same hosts (for example 5, 2 and 7 against 6, 0 and 5 here), because **Reports** counts by the day of the meeting, includes cancelled bookings and counts every kind of event type. The reason is on the Reports page, in the second **Important** box after Figure 3.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Choose who gets the next booking](Choose-who-gets-the-next-booking)
- [See your team's bookings and numbers](See-your-teams-bookings-and-numbers)
- [See your team](See-your-team)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
