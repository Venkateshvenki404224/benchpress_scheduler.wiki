Use this page when you want customers to book with your team and not with one named person. At the end, you have a team event type, **Onboarding call**, and one link that you can paste into an email or onto your website. Time needed: about 10 minutes.

**Who:** Team managers, that is, a host who is marked as the manager of a team. You make the event type once. Your customers then book through one link, and Benchpress gives each booking to one of your free hosts.

**If you run the workspace:** you can also make team event types. Hosts who are not in a team do not see the team choice. See [Change who is in your team](Change-who-is-in-your-team) to put people in a team first.

> **Quick version.** Open **Event types**, click **New event type** and **Blank** (steps 1 to 3). Under **Who is this for?** choose your team (steps 4 to 6). Type a **Title** and a **Link name** (steps 7 and 8). Open the **Team** tab and add your hosts (steps 9 to 12). Click **Create** (step 13). Open the **Team** list and click **Copy link** (steps 14 to 17). Open the link to see what a customer sees (steps 18 to 20).

> **In plain words.**
> - *Round robin* means one team link gives each booking to one free host of the team, by a written rule. The rule favours the host who is furthest behind, so the hosts do not always come in a fixed order. The next page, [Choose who gets the next booking](Choose-who-gets-the-next-booking), says what the rule is.
> - A *team event type* is a meeting type that belongs to the team, not to one person. Its link starts with the team's name.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Make sure your team exists and has the hosts you want in it. See [See your team](See-your-team).
- Decide a name for the meeting, such as `Onboarding call`, and a short link name made of lower-case words joined by dashes, such as `onboarding-call`.
- Each host needs weekly hours. A host who has no hours is never free, so that host never gets a booking. See [Set your weekly hours](Set-your-weekly-hours).

## Steps

1. Click **Event types** in the menu (the second icon from the top).
2. Click **New event type**.
3. Click **Blank**. The **New event type** screen opens on the **Details** tab. Page [Create your first event type](Create-your-first-event-type) shows these clicks in pictures.
4. Click the **Who is this for?** box (marker 1 in Figure 1).
5. Choose **Team: Demo Sales**. In your workspace, choose your team's name. The box has a **Me** choice and one choice for each team you are in.
6. Look at **Kind** (marker 2). It switches to **Round robin** by itself. Leave it.

   The words under **Kind** say "Rotates between team members". The choices **One-on-one** and **Group** turn grey, because they are for one host only.
7. Click the **Title** box and type `Onboarding call`.
8. Click the **Link name** box and type `onboarding-call`. The line under the box shows the link: it begins with `/book/t/` and your team's link name, then your link name.

![New event type screen. 1 Who is this for set to Team: Demo Sales, 2 Kind set to Round robin.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/share-one-link-for-the-team-01-team-owner.png)

*Figure 1. Who is this for? with a team chosen, and Kind on Round robin.*

| Marker | What it is |
|---|---|
| 1 | **Who is this for?**: choose **Team: Demo Sales**. The line **Pick a team to use round robin or collective** is under it |
| 2 | **Kind**: **Round robin** is chosen for you. It is the kind that rotates between hosts |

9. Click the **Team** tab (marker 1 in Figure 2). It shows only for a team event type. At first it says **No hosts yet.** A line at the top of the screen says "Add the hosts on the Team tab before you share this link."
10. Click the **Add host** box (marker 2) and type `Demo Host`.
11. Click a name in the list. The host is added in a row.
12. Do this for each host who should take bookings. In Figure 2 there are three: Demo Host One, Demo Host Two and Demo Host Three. Look at **Role** (marker 3). It says **Rotates** for each new host. Leave **Priority** on **Medium** and **Weight** on **100** for now.

   A host who is already in the list is not offered again. **Rotates** means Benchpress chooses between this host and the other rotating hosts for each booking, by the rule in [Choose who gets the next booking](Choose-who-gets-the-next-booking), where **Priority** and **Weight** are explained.

> **Important.** The other choice in the **Role** box is **Always included**. Use it for a host who must attend every meeting of this type, such as a senior person who joins each call. That host is not chosen between others. The meeting is offered only at times when that host is free, and that host is on every booking, together with one rotating host. The event type needs at least one rotating host as well.

**To make one host Always included** (do steps 9 to 12 first; no picture shows this):

- On the **Team** tab, find the row of that host.
- Click the **Role** box of that row and choose **Always included**.
- The **Priority** box of that row turns grey. Leave it. **Weight** has no effect on this host either.
- Leave the other hosts on **Rotates**. Click **Create** (step 13), or **Save** on an event type that already exists.

> **Important.** **Priority** and **Weight** apply only to hosts on **Rotates**. They decide which rotating host gets the next booking. An **Always included** host is on every booking and is never chosen between hosts. The **Role**, **Priority** and **Weight** boxes show only when **Kind** is **Round robin**. On a **Collective** type every host attends, so these boxes are not shown.

![Team tab with three hosts. 1 Team tab, 2 Add host, 3 Role Rotates.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/share-one-link-for-the-team-02-team-tab.png)

*Figure 2. The Team tab with three hosts added.*

| Marker | What it is |
|---|---|
| 1 | The **Team** tab: it holds the hosts of this event type |
| 2 | **Add host**: type a name, then click the person in the list |
| 3 | **Role**: **Rotates** means this host is one of the hosts Benchpress chooses between. **Always included** means this host attends every meeting |

13. Click **Create**, the green button at the top of the screen. Click it once. The event type is saved.

> **Important.** A team link gives bookings only to the hosts you list on the **Team** tab. A person who is in your team but not in this list gets nothing from this link.

14. Click **Event types** in the menu again.
15. Click the **Team** choice next to **Mine** (marker 1 in Figure 3). It shows your team's event types, not your own.
16. Find the new card, **Onboarding call** (marker 2). It shows `30 min · Round robin`, the team's name **Demo Sales** and the end of the link.
17. Click **Copy link** (marker 3) on the card. The whole link is copied. Paste it into an email, a message or your website. Press **Ctrl+V** (on a Mac, **Command+V**).

![Event types list with the Team choice. 1 Mine and Team, 2 the new card, 3 the link line with Copy link.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/share-one-link-for-the-team-03-team-list.png)

*Figure 3. The Team list with the new Onboarding call card next to Support call and Team interview.*

| Marker | What it is |
|---|---|
| 1 | **Mine** and **Team**: click **Team** to see your team's event types |
| 2 | The new card, **Onboarding call** |
| 3 | The link line. **Copy link** is at its end. Click it to copy the link |

18. Open the link in a new browser window to see what your customer sees. Figure 4 shows the same kind of page for the practice **Support call**. The team's name (marker 1) is shown as the owner. There is no host's name.
19. Look at the line under the title (marker 2).

   The line "Answered by the next host in turn." is the description that was typed for the Support call. Benchpress does not add it to every round robin link. Your **Onboarding call** shows its own description, or none.
20. Look at the list of times (marker 3). Each time is a time when at least one of your hosts is free. The days and times in your picture will differ from Figure 4, because they follow today's date and your hosts' hours.

The times are shown in the time zone of the customer, not of your hosts. Figure 4 was taken for a customer in India. Each host's weekly hours are set in that host's own time zone. So when a host works in New York or London, that host's hours fall in the evening or at night for the customer in India. Those times come later in the list, which scrolls. See [How time zones work](How-time-zones-work).

![Team booking page for Support call. 1 team name, 2 the line Answered by the next host in turn, 3 the times.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/teams/share-one-link-for-the-team-04-team-booking-page.png)

*Figure 4. What your customer sees on a team link.*

| Marker | What it is |
|---|---|
| 1 | The team's name **Demo Sales**, shown as the owner of the page |
| 2 | The description of the Support call: "Answered by the next host in turn." |
| 3 | The list of times the customer can pick. Each one is a time when a host of the team is free |

Your customer then picks a day and a time and fills the form, the same way as on a host's own link. See [What your customer sees](What-your-customer-sees).

## What you should see

You see the card **Onboarding call** in the **Team** list (Figure 3), with:

- the text `30 min · Round robin`,
- the team's name on a small label,
- a link that begins with `/book/t/` and your team's link name,
- the switch **On**.

When you open the link, you see the team's name and the times (Figure 4).

**Check yourself.** Open the link signed out, in a private browser window. Do you see times to pick? Then the link works.

## If something goes wrong

**Who is this for? only offers Me.**

Only a team manager or the workspace admin can make team meeting types. You are not the manager of a team, or not in a team yet. When you hold the mouse over **Round robin** or **Collective**, the screen says why: **Only a team manager or an admin can make team event types.** or **You are not in a team yet.** Ask the workspace admin.

**The link shows no times.**

None of the hosts on the **Team** tab is free in the days ahead. Check the hosts' weekly hours and any days off in **Availability**. A host you have not added on the **Team** tab does not count.

**The screen says "Add the hosts on the Team tab before you share this link."**

The **Team** tab has no hosts. Add at least one host (steps 10 and 11), then click **Create**.

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Choose who gets the next booking](Choose-who-gets-the-next-booking)
- [Have several hosts join the same meeting](Have-several-hosts-join-the-same-meeting)
- [Check how bookings were shared out](Check-how-bookings-were-shared-out)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
