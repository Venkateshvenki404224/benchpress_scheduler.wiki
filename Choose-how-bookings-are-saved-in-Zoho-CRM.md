Use this page when you want to choose how a booking is written to Zoho CRM. At the end, you have saved your choices, and you know that they take effect once Zoho is linked. Time needed: about 5 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin.

> **Quick version.** Open **Integrations** and scroll to **Zoho CRM** (step 1). Choose **Save new bookings as** (step 2). Check **Lead source** (step 3), **Run Zoho workflow rules** (step 4) and **When a booking is cancelled** (step 5). Click **Save** (step 6). A message says **Zoho CRM settings saved** (step 7).

> **In plain words.**
> - *Zoho CRM* is where a business keeps its customers and leads.
> - A *lead* is a person who may become a customer. A *contact* is a person you already deal with. An *account* is the company a contact works for.
> - A *workflow rule* is an automatic step that you set up in Zoho, such as sending a welcome email when a new lead appears.
> - The **orange circles with numbers** on the picture are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the picture (such as Demo Co Consulting) are practice data. They are invented. In your own workspace, you see your own name.

Benchpress connects Zoho with your workspace together with you during onboarding. Until then the Zoho card on **Integrations** says **Not connected**. You can take bookings with Jitsi video links in the meantime.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Know that the screen says: "These choices are saved now and apply once you link Zoho." Nothing is sent to Zoho before then.
- Decide with the person who owns Zoho how new customers should be saved. If you are not sure, keep the choices as they are.

## Steps

1. Open **Integrations** in the menu at the side of the screen. It is the eighth icon from the top, a plug. Scroll down to the panel **Zoho CRM**, inside the **Zoho** card. Use the mouse wheel, or drag two fingers on a touchpad.
2. Look at **Save new bookings as** (marker 1 in Figure 1). **Lead** is chosen. Click another choice only if you want it:
   - **Lead**: the customer becomes a lead, matched by email.
   - **Contact**: the customer becomes a contact, matched by email.
   - **Contact and Account**: Benchpress also finds or creates the company, from the booking's Company answer or from the email domain.
3. Look at **Lead source** (marker 2). It says `Benchpress Scheduler`. Leave it, or type your own name for the source.
4. Look at **Run Zoho workflow rules** (marker 3). The switch is off. Leave it off, unless the person who owns Zoho asks you to turn it on. It lets your Zoho automations react to records made from bookings.
5. Look at **When a booking is cancelled** (marker 4). It says **Mark the event as cancelled**. The other choice is **Leave the event as it is**. Leave the first one, unless you want the second.
6. Click **Save** (marker 5). Click it once.

![Integrations screen, Zoho CRM panel. 1 Save new bookings as, 2 Lead source, 3 Run Zoho workflow rules, 4 When a booking is cancelled, 5 Save.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/choose-how-bookings-reach-zoho-crm-01-crm-panel.png)

*Figure 1. The Zoho CRM panel with its default choices.*

| Marker | What it is |
|---|---|
| 1 | **Save new bookings as**: **Lead**, **Contact** or **Contact and Account**. **Lead** is chosen. Choose again only if you want a different one |
| 2 | **Lead source**: the name for where the lead came from. Leave it |
| 3 | **Run Zoho workflow rules**: a switch. It is off. Leave it off |
| 4 | **When a booking is cancelled**: **Mark the event as cancelled** or **Leave the event as it is**. Leave it |
| 5 | **Save**: click it once to keep the choices |

7. Look for the message **Zoho CRM settings saved**. It shows for a short time.

> **Important.** The choices are kept now, but they apply only once Zoho is linked with your workspace. Benchpress does that together with you during onboarding. Until then no booking is sent to Zoho.

## What you should see

You see (Figure 1):

- your choices in the four places, the same as you left them,
- the message **Zoho CRM settings saved** after **Save**.

**Check yourself.** Reload the screen and scroll to **Zoho CRM** again. Are your choices still there? Then they are saved.

## If something goes wrong

**You do not see the Zoho CRM panel.**

Only the workspace admin sees it. A host does not.

**You are not sure which choice to take.**

Leave the choices as they are. Ask the person who owns Zoho. Benchpress also goes through them with you during onboarding.

If it still does not work, write to your Benchpress contact.

## What to do next

- [Connect Zoho CRM, Calendar and Meeting (with Benchpress)](Connect-Zoho-CRM-Calendar-and-Meeting-with-Benchpress)
- [Check what was sent, in the Integration log](Check-what-was-sent-in-the-Integration-log)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
