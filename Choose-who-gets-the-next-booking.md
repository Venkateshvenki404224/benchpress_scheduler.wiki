Use this page when a team link gives bookings to the wrong host, or when one host should get more bookings than another. At the end, you have set a priority and a weight for your hosts, and you can say in four plain steps how Benchpress chooses. Time needed: about 10 minutes.

**Who:** Team managers, that is, a host who is marked as the manager of a team. It applies to round robin event types, the kind that rotates between hosts. See [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin).

> **Quick version.** Open **Event types**, click **Team**, and open your team's event type (step 1). Open its **Team** tab (step 2). Find **Priority** and **Weight** of a host (step 3). Read the rule under the hosts (step 4). Change **Weight** (step 5) and click **Save** (step 6). Use **Priority** only to put one host first (step 7). The rule section says how the choice is made.

> **In plain words.**
> - *Round robin* means one team link gives each booking to one free host of the team, by a written rule.
> - *Priority* says which hosts come first: **High**, **Medium** or **Low**.
> - *Weight* is a number that says how big a share a host should get. A host with weight 200 should get about twice as many bookings as a host with weight 100.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Have a round robin event type with hosts on its **Team** tab, such as **Onboarding call** from [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin).
- Decide what you want. Do you want one host to be chosen first whenever that host is free? Use **Priority**. Do you want hosts to share bookings in a fixed proportion? Use **Weight**.

## Steps

1. Click **Event types** in the menu. Click **Team** next to **Mine**. Click the title of your team's event type, **Onboarding call**. The editor opens.
2. Click the **Team** tab. Each host has a row with **Role**, **Priority** and **Weight**. Figure 1 shows the three hosts of **Onboarding call**.
3. Find **Priority** (marker 1 in Figure 1) and **Weight** (marker 2) in the row of Demo Host Three. In the practice data every host is **Medium** with weight **100**, so they share bookings equally.
4. Read the grey text under the hosts at the bottom of the tab (marker 1 in Figure 2). It is the rule, in the screen's own words. The next section says it in four plain steps.

![Team tab of Onboarding call. 1 Priority of Demo Host Three, 2 Weight of Demo Host Three typed as 50, 3 Save.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/choose-who-gets-the-next-booking-01-priority-weight.png)

*Figure 1. The Team tab with 50 typed in the Weight box of the third host. It is not saved yet: the label Unsaved changes shows.*

| Marker | What it is |
|---|---|
| 1 | **Priority**: **High**, **Medium** or **Low**. Click the box to choose |
| 2 | **Weight**: a whole number. Type a new one, here `50` |
| 3 | **Save**: click once to keep the change (step 6) |

![Rule text under the hosts. 1 the sentence that starts Who gets the meeting.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/choose-who-gets-the-next-booking-02-rule.png)

*Figure 2. The rule under the list of hosts.*

| Marker | What it is |
|---|---|
| 1 | The rule. It starts "Who gets the meeting". Read it with the four steps in the next section |

5. To change a host's share, click the **Weight** box (marker 2 in Figure 1) of that host and type a whole number. The screen accepts 1 to 1000. Leave the other hosts on `100`. For example, to give the third host half the share of the others, type `50` in that host's row, as Figure 1 shows. A number outside the range turns the box red and the screen says "Enter 1 to 1000."
6. Click **Save** (marker 3 in Figure 1). The new values stay when you open the event type again.

**Worked example.** Three hosts on the same priority. Their weights are 100, 100 and 50. Benchpress divides each host's bookings by the weight, so the host with 50 reaches the same score after half as many bookings. Over 10 bookings the split is about 4, 4 and 2. With weights 100, 100 and 200 it is about 2 or 3, 2 or 3 and 5 of 10. The split shows over many bookings, not in each small group of two or three. Early on, one host can get a few in a row, as [Check how bookings were shared out](Check-how-bookings-were-shared-out) explains.

To undo, type `100` in the **Weight** box again and click **Save**.

### Only if you want one host to come first: Priority

Use **Priority** only when one host should be chosen whenever that host is free, and the others only when that host is busy.

7. Click the **Priority** box of that host and choose **High** (marker 1 in Figure 3). To make a host come last, choose **Low**. Click **Save** (marker 3).

> **Important.** Priority is checked before weight. A host on **High** gets the booking whenever that host is free, however large the other weights are. Weight only decides between hosts of the same priority. Do not set **High** on a live event type to give a host a bigger share: use **Weight** for that.

![Team tab after Save. 1 Priority High, 2 Weight 200, 3 Save.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/choose-who-gets-the-next-booking-03-saved.png)

*Figure 3. A host on Priority High with Weight 200, saved. In this picture the weight has no effect, because the host is on High.*

| Marker | What it is |
|---|---|
| 1 | **Priority**: now **High** |
| 2 | **Weight**: here `200`, which does nothing while the host is **High** |
| 3 | **Save**: click once to keep the changes |

To undo, set **Priority** back to **Medium** and click **Save** again.

## The rule in four plain steps

When a customer picks a time on your team's link, Benchpress goes through these four steps:

1. **Only free hosts count.** A host who is busy at that time, or who is not working, is left out.
2. **The highest priority wins.** If one free host is **High** and the others are **Medium**, the **High** host gets the booking.
3. **Then the host with the fewest bookings for their weight.** For each host, Benchpress takes the bookings of this event type made in the last 30 days (not cancelled, declined or expired ones) and divides the number by the weight. The lowest result wins. Other event types of the team are not counted. With equal weights, that is the host with the fewest bookings.
4. **Then the host who was booked longest ago.**

If two hosts are still equal after all four steps, the screen says the choice is a random pick. If your hosts work in different countries, remember that each host's weekly hours are set in the host's own time zone. See [How time zones work](How-time-zones-work). To see how many bookings each host has had, see [Check how bookings were shared out](Check-how-bookings-were-shared-out).

## When a host is on leave

A manager cannot switch a person off. Use one of these:

- **Ask the host to close those days** in **Availability**. See [Close a day or take time off](Close-a-day-or-take-time-off). The host gets no team bookings on those days, and everything else stays as it is. This is the best choice for a holiday.
- **Ask the workspace admin to switch the person off.** See [Switch a person off or on](Switch-a-person-off-or-on). Bookings that already exist stay as they are.
- **Do not take the host off the Team tab for a short leave.** Removing the row deletes the host's **Priority** and **Weight**. You would have to add the host again and set them again.

Bookings the host already has on the days of the leave are not moved. Look at them in **Bookings** and [move](Move-a-booking-to-another-time-host) or [cancel](Cancel-a-booking-host) the ones that cannot go ahead.

## What you should see

You see the **Team** tab of the event type, with:

- the new **Weight** in the box of the host you changed (marker 2 in Figure 1),
- the host on **High**, if you set one (marker 1 in Figure 3),
- no **Unsaved changes** label next to **Save**.

**Check yourself.** Close the editor, open the same event type again and open the **Team** tab. Do the values you saved still show? Then they are saved.

## If something goes wrong

**The Weight box turns red and says "Enter 1 to 1000."**

The box is empty, or the number is less than 1 or more than 1000. Type a whole number from 1 to 1000, then click **Save**.

**One host gets every booking.**

That host probably has a higher **Priority** than the others and is free at those times. Set the priorities to the same value, then save.

**A host gets no bookings.**

Check the host's weekly hours in **Availability**. A host who is not free at the times customers choose cannot be chosen.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Check how bookings were shared out](Check-how-bookings-were-shared-out)
- [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin)
- [Have several hosts join the same meeting](Have-several-hosts-join-the-same-meeting)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
