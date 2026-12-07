Use this page when you want your booking pages to link to your privacy policy and ask customers to tick a box before they book. At the end, every booking page of your workspace shows the link and the box, and you know how to switch them off again. Time needed: about 5 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin.

> **Quick version.** Open **Workspace** (step 1). Type your policy web address in **Privacy policy address** (step 2). Type your sentence in **Consent text** (step 3). Click **Save** (step 5). Open any booking page, pick a time, and look for the tick box and the **Privacy policy** link (step 6).

> **In plain words.**
> - A *privacy policy* is a page on your own website that says how you look after your customers' details. Benchpress Scheduler does not write it for you. You give it the web address of yours.
> - A *consent box* is a small box that a customer must tick before the **Confirm** button books the meeting. The words next to it are your *consent text*.
> - These two settings are for the whole workspace. They show on every booking page, for every host and every team.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Co Consulting) are practice data on most pictures. They are invented. In your own workspace, you see your own name.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Have the web address of your privacy policy ready. It must start with **https://**.
- Decide the one sentence you want next to the box, for example "I agree to be contacted about this meeting." It can be up to 500 characters long.
- Know that these settings are shown to **every** customer who books with **anyone** in your workspace.

## Steps

1. Open **Workspace** in the menu at the side of the screen. It is the eleventh and last icon, a building. Scroll to the **Booking pages** panel. It says "What invitees see".
2. Click the **Privacy policy address** box (marker 1) and type the address of your policy. The practice workspace uses `https://example.com/privacy`.
3. Click the **Consent text** box (marker 2) and type your sentence. The practice workspace uses "I agree to be contacted about this meeting." Customers must tick a box with this text before they book.
4. Look at the switch **Show "Powered by Benchpress Scheduler"** (marker 3). It is a separate setting for the small line "Powered by Benchpress Scheduler" at the bottom of booking pages. Leave it as it is for this task.

   It is on now. You may switch it off if you do not want that line: your booking pages then show no such line, and nothing else changes. It does not affect the privacy link or the tick box.

![Workspace screen, Booking pages panel, filled in. 1 Privacy policy address, 2 Consent text, 3 Powered by switch.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/add-your-privacy-policy-and-consent-01-booking-pages.png)

*Figure 1. The Booking pages panel with both boxes filled in.*

| Marker | What it is |
|---|---|
| 1 | **Privacy policy address**: the web address of your policy |
| 2 | **Consent text**: the words shown next to the tick box |
| 3 | **Show "Powered by Benchpress Scheduler"**: the small line at the bottom of booking pages (not part of this task) |

5. Click **Save** (marker 1 in Figure 2) at the top right of the screen. Click it once. It saves every panel on this screen, so check the other panels first.

![Workspace screen with the Save button at the top right. 1 Save.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/add-your-privacy-policy-and-consent-02-save.png)

*Figure 2. The Save button.*

| Marker | What it is |
|---|---|
| 1 | **Save**: keeps every setting on the screen |

6. Open one of your booking pages in a window where you are signed out. Pick a day and a time. On the **Your details** step, look under the last box of the form, right before the **Confirm** button (Figure 3). You see:
   - the tick box with your consent text (marker 1),
   - the link **Privacy policy** (marker 2) under it.

![Booking form, step Your details. 1 consent tick box, 2 Privacy policy link.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/add-your-privacy-policy-and-consent-03-consent-on-form.png)

*Figure 3. What your customer sees on the form.*

| Marker | What it is |
|---|---|
| 1 | The tick box with your **Consent text**. The customer must tick it before booking |
| 2 | The **Privacy policy** link. It opens your policy in a new tab |

7. To switch both off again, clear the **Privacy policy address** box and the **Consent text** box (delete everything in them) and click **Save**. Open a booking page again. The tick box and the link are gone.

## What you should see

You see (Figure 3):

- a tick box with your sentence, under the last box of every booking form, right before **Confirm**,
- a **Privacy policy** link under the box,
- a **Privacy** link at the bottom of the booking page, next to the "Powered by" line.

A customer who does not tick the box cannot book. With the boxes empty, none of these show.

**Check yourself.** Open the booking page signed out. Can you see the tick box? Then the setting works. Did you clear the boxes? Then the form has no tick box.

## If something goes wrong

**A red message says "Enter a full address starting with https://".**

The address is not complete. Start it with **https://** and write the full name of your website, for example `https://example.com/privacy`. Then click **Save** again. Nothing is saved until the red message is gone.

**You see no tick box on the booking page.**

The **Consent text** box is empty, or you have not clicked **Save**. Fill in the box, click **Save**, and open the booking page again. If the page was already open, reload it.

**You see the tick box but no Privacy policy link.**

The **Privacy policy address** box is empty. Fill it in and click **Save**. The tick box and the link are two separate settings.

**A customer says they cannot book.**

They have not ticked the box. Ask them to tick it. See [A customer cannot book](A-customer-cannot-book) if the page shows another message.

**You do not see Workspace in the menu.**

Only the person who runs the workspace sees **Workspace**.

If it still does not work, write to your Benchpress contact.

## What to do next

- [Set the workspace defaults](Set-the-workspace-defaults)
- [Add your logo and colours](Add-your-logo-and-colours)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
