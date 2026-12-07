Use this page when you want your customers to book a time without leaving your own website. At the end, you have copied the code for one meeting type, and you know which list of websites must include yours. Time needed: about 5 minutes.

**Who:** Hosts, that is, anyone who takes bookings, together with the person who looks after your website (your web person).

**If you run the workspace:** you keep the list of websites that may show your booking pages. See the last part of the steps, and [Set the workspace defaults](Set-the-workspace-defaults).

> **Quick version.** Open the **Share** tab of your meeting type (steps 1 to 3). Look at **Embed on your site** (step 4). Click **Copy code** (step 5). Check the note about allowed sites (step 6). Give the code to your web person (step 7). An admin adds your website to the list in **Workspace** (steps 9 to 14). The Steps section shows each screen.

> **In plain words.**
> - To *embed* a page means to show it inside another page. The booking page then appears inside your own website, and your customer never leaves your site.
> - The *code* is a few lines of text that tell your website to show the booking page. You do not read it. You copy it and give it to your web person.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Host Two) are practice data on most pictures. They are invented. In your own workspace, you see your own names.

## Before you begin

- Sign in. See [Sign in and sign out](Sign-in-and-sign-out).
- Have the meeting type ready. This page uses "Tax review (30 min)" from [Create your first event type](Create-your-first-event-type).
- Know who looks after your website. Pasting the code into a page is their job, or yours if you edit the website yourself.
- Ask your admin to add your website to **Allowed websites** first (steps 9 to 14). If your website is not on the list, the booking page does not appear in it. When the list is empty, no other website can show your booking page.

## Steps

1. Open **Event types**.
2. Click the card **Tax review (30 min)**. If you need help, see [Preview and share your booking link](Preview-and-share-your-booking-link).
3. Click the tab **Share**. The **Share** tab opens (Figure 1).
4. Look at **Embed on your site** and the box under it (marker 1 in Figure 1). The box holds the code. The code is blurred in the picture. You do not need to read it.
5. Click **Copy code** (marker 2). A message says **Code copied**. Click it once. The code is now ready to paste.
6. Read the note under the button (marker 3). It says that only the websites in **Allowed websites** (in the Workspace settings) may show your booking page. Empty means no other site can. An admin can change the list.

7. Give the code to your web person, or paste it into your website where the booking page should appear. To paste, press **Ctrl+V** (on a Mac, **Command+V**).

![Share tab of Tax review. 1 the Embed on your site code box, 2 the Copy code button, 3 the note about allowed sites.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/put-the-booking-page-on-your-website-01-embed-code.png)

*Figure 1. The Share tab. The link and the code boxes are blurred in this picture.*

| Marker | What it is |
|---|---|
| 1 | The code box under **Embed on your site**: the part of the tab for a page on your own website |
| 2 | **Copy code**: click it to copy the code (step 5) |
| 3 | The note about **Allowed websites**: your website must be on the list (steps 6 and 9 to 14) |

8. Look at Figure 2. This is a practice website with the booking page inside it. It works because the practice website was added to **Allowed websites** first. Your customer sees your own page (marker 1). The booking page (marker 2) sits in the page, with its calendar, its times and its time zone line. The customer chooses a time on your own website.

![Practice customer website with the booking page inside it. 1 the customer's own page, 2 the booking page inside it.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/put-the-booking-page-on-your-website-02-inline-on-site.png)

*Figure 2. A practice website with the booking page shown in it. The address bar is cropped.*

| Marker | What it is |
|---|---|
| 1 | The customer's own page. Everything here belongs to the website |
| 2 | The booking page inside it. The customer picks a day and a time here, as on the page in [Preview and share your booking link](Preview-and-share-your-booking-link) |

### If you run the workspace: list your website

Only an admin can change the list of websites. Skip these steps if you are not an admin.

9. Sign in as an admin.
10. Open **Workspace** in the menu at the side of the screen. It is the eleventh and last icon, a building.
11. Scroll to the panel **Booking pages**.
12. Click the box **Allowed websites** (marker 1 in Figure 3).
13. Type your website address, for example `https://www.example.com`. Type one website on each line. Type the address of the site only: start with `https://`, then the name, and nothing after it. Do not type a page name or a slash at the end.
14. Click **Save** at the top of the screen. A message says **Workspace settings saved**. The picture does not show this click, because the practice workspace keeps its list empty.

![Booking pages panel of the Workspace screen. 1 the Allowed websites box with an example address typed in.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/event-types/put-the-booking-page-on-your-website-03-allowed-sites.png)

*Figure 3. The Allowed websites box with a practice address typed in. It was not saved.*

| Marker | What it is |
|---|---|
| 1 | **Allowed websites**: type one website address on each line (step 13). It is the list that the note on the **Share** tab talks about |

> **Important.** If the box is empty, no other website can show your booking pages. Only the websites on the list may show them. Add every website that should have a booking page. Your own booking link keeps working either way.

## What you should see

- After step 5, the message **Code copied**.
- After your web person pastes the code and the website is on the list, your website shows the booking page (Figure 2) in the place where they pasted it.

**Check yourself.** Open your own website in a new tab. Do you see the calendar and the times of your meeting type? Then it works. Pick a time to look, but do not click **Confirm**, because a booking made here is a real booking.

## What your customer sees

Your customer sees your own website with the booking page in it. They choose a day and a time, type their name and email, and book. The confirmation appears in the same place. See [What your customer sees](What-your-customer-sees).

## If something goes wrong

**The place for the booking page stays empty on your website.**

Your website is probably not on the allowed list.

1. Ask your admin to add your website address in **Workspace**, under **Allowed websites** (steps 9 to 14).
2. Reload your website.

**The screen says "\"...\" is not a website address. Use one per line, like https://example.com (no path)."**

The address in the box has a page name after the site name. Remove what follows the site name, and click **Save** again.

**You clicked Copy code and nothing pastes.**

1. Click **Copy code** again and wait for the message **Code copied**.
2. If the message says **Could not copy. Select the text and copy it yourself.**, click in the code box, press **Ctrl+A** (on a Mac, **Command+A**), then **Ctrl+C** (on a Mac, **Command+C**).

**The booking page says "Page not found".**

The meeting type is switched off. Switch it on. See [Copy, switch off or delete an event type](Copy-switch-off-or-delete-an-event-type).

If it still does not work, ask the person who manages your Benchpress Scheduler workspace.

## What to do next

- [Add a "Book a time" button to your website](Add-a-Book-a-time-button-to-your-website)
- [Preview and share your booking link](Preview-and-share-your-booking-link)
- [What your customer sees](What-your-customer-sees)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
