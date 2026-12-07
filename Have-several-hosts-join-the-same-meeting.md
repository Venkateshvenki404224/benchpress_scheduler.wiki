Use this page when a customer should meet two or more of your hosts in the same call, for example an interview with two interviewers. At the end, you know how a team link of the kind **Collective** works, and how to tell it from a round robin link. Time needed: about 5 minutes.

**Who:** Team managers, that is, a host who is marked as the manager of a team.

> **Quick version.** Open **Event types**, click **Team**, and open **Team interview** (step 1). On the **Details** tab, find **Kind** (step 2). Open the **Team** tab and read the list of hosts (steps 3 and 4). Open the link signed out to see the times (step 5). To make your own, follow [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin) and choose **Collective** (step 6). You change nothing on this page.

> **In plain words.**
> - *Collective* means every host in the list takes part in the same meeting. The customer books one time, and all the hosts attend.
> - *Round robin* is the other team kind. It gives each booking to one host only. See [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin).
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Know which hosts must attend. Each one needs weekly hours. A time is only offered when every one of them is free. See [Set your weekly hours](Set-your-weekly-hours).

## Steps

1. Click **Event types** in the menu. Click **Team** next to **Mine**. Click the title of **Team interview**. The editor opens on the **Details** tab.
2. Scroll down to **Kind** (marker 1 in Figure 1). **Collective** is chosen. The words under it say "All team members attend". The card **How invitees see it** says `30 min · Collective`. The **Description** says "Two hosts join the same call." This is the text your customer reads.

![Details tab of Team interview. 1 Kind set to Collective.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/meet-a-customer-together-01-collective.png)

*Figure 1. Kind: Collective on the Team interview event type.*

| Marker | What it is |
|---|---|
| 1 | **Kind**: **Collective**, "All team members attend" |

3. Click the **Team** tab. It lists the hosts of this event type (marker 1 and marker 2 in Figure 2). Here they are Demo Host One and Demo Host Two.
4. Look at the rows. Each row has only a name and an **X** button to remove the host. There is no **Priority** and no **Weight** box, because nobody is chosen: all the listed hosts attend. A **Collective** event type has no rotation.

   A round robin type is different: each row also has **Role**, **Priority** and **Weight** (see [Choose who gets the next booking](Choose-who-gets-the-next-booking)).

![Team tab of Team interview. 1 first host, 2 second host.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/meet-a-customer-together-02-always-included.png)

*Figure 2. The Team tab of Team interview: two rows, each with a name and an X, and no Priority or Weight box.*

| Marker | What it is |
|---|---|
| 1 | The first host, Demo Host One |
| 2 | The second host, Demo Host Two |

> **Warning.** Do not click the **X** on a host row or click **Save** unless you mean to change the event type. Removing a host means that person no longer joins the meeting. To leave without a change, click **Event types** at the top of the screen.

5. Open the link of the event type, `https://your-workspace-address/book/t/your-team/team-interview`, in a new browser window. Figure 3 shows the page. The team's name (marker 1) is the owner. Look at the times (marker 2). The days and times in your picture will differ.

   The times are only times when **both** hosts are free, so you see fewer times than on a round robin link. Here is the difference for the same people:

   | Kind | Who attends one booking | A time is shown when |
   |---|---|---|
   | **Round robin** | one host | at least one host is free |
   | **Collective** | all the hosts | all the hosts are free |
6. To make an event type like this, follow [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin). Do its steps 1 to 5 to start a new event type and choose your team as the owner. In step 6, **Kind** switches to **Round robin** by itself. Click **Collective** in the **Kind** list instead. The words under it say "All team members attend". Then add the hosts on the **Team** tab (steps 9 to 12 of that page). The **Kind** list only offers **Round robin** and **Collective** after you choose a team in **Who is this for?**.

   Do you want one host on every meeting and the others in turn? That is not **Collective**. Keep **Round robin** and give that one host the role **Always included**. The steps are on [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin), in the box after step 12.

![Team interview booking page. 1 team name, 2 the times.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/meet-a-customer-together-03-team-interview-page.png)

*Figure 3. What your customer sees on a Collective link.*

| Marker | What it is |
|---|---|
| 1 | The team's name **Demo Sales** |
| 2 | The times: each one is free for every host in the list |

## What you should see

You see the **Team interview** editor with **Kind** on **Collective** (Figure 1) and two hosts on the **Team** tab (Figure 2). The booking page shows the team's name and a short list of times (Figure 3).

**Check yourself.** Do the hosts on the **Team** tab have no **Priority** or **Weight** box? Then the event type is **Collective**. Every listed host attends.

## If something goes wrong

**The link shows no times, or very few.**

A time is offered only when every host in the list is free. The more hosts you add, the fewer times there are. Check each host's weekly hours in **Availability**, or remove a host who does not need to attend.

**I see Priority and Weight next to each host.**

The kind is **Round robin**, not **Collective**. Each booking goes to one host. Open the **Details** tab and look at **Kind**.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Share one link for the whole team](Share-one-link-for-the-whole-team-round-robin)
- [Choose who gets the next booking](Choose-who-gets-the-next-booking)
- [See your team](See-your-team)
- [How time zones work](How-time-zones-work): for a team in different countries. Each host's hours are set in that host's own zone, and customers see times in their own zone
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
