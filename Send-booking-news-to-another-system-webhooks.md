Use this page when you want another system, such as your own office tool, to be told every time a booking is made, moved or cancelled. At the end, your workspace sends that news to the address you give it. Time needed: about 5 minutes.

**Who:** The person who runs the workspace, that is, the workspace admin. You do this together with the developer who looks after the other system.

> **Quick version.** Open **Integrations** and scroll to **Webhooks** (step 1). Click **Add webhook** (step 2). Type the address your developer gave you (step 3). Leave the three events ticked (step 4) and the switch on (step 5). Click **Add webhook** (step 6). Copy the signing secret and click **I have saved it** (steps 7 and 8). Click **Send test** (step 9).

> **In plain words.**
> - A *webhook* is a message that Benchpress Scheduler sends to another system each time a booking is made, moved or cancelled.
> - Your developer sets up the other system to receive the messages. Benchpress gives your developer the developer notes. Ask your Benchpress contact for them.
> - The **orange circles with numbers** on the pictures are *markers*. Each number matches a number in the text.
> - The orange **Demo data** label and the names in the pictures (such as Demo Co Consulting) are practice data on most pictures. They are invented. In your own workspace, you see your own name.

## Before you begin

- Sign in as the workspace admin. See [Sign in and sign out](Sign-in-and-sign-out).
- Ask your developer for the address that will receive the messages. It starts with `https://`.
- Know that after you add a webhook, every new booking is sent to that address. Add it only when your developer is ready.

## Steps

1. Open **Integrations** in the menu at the side of the screen. It is the eighth icon from the top, a plug. Scroll down until you see the **Webhooks** card (marker 1 in Figure 1).
2. Look at the status at the top right of the card (marker 2). It says how many webhooks are switched on, for example **1 active**. Then click **Add webhook** (marker 3). A box opens.

![Webhooks card on the Integrations screen. 1 Webhooks, 2 1 active, 3 Add webhook.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/send-booking-news-to-another-system-01-webhooks-card.png)

*Figure 1. The Webhooks card. The address of each webhook is hidden in this picture.*

| Marker | What it is |
|---|---|
| 1 | **Webhooks**: the name of the card |
| 2 | **1 active**: how many webhooks are switched on |
| 3 | **Add webhook**: click it to open the box (step 2) |

3. Click the **Address that receives events** box (marker 1 in Figure 2) and type the address from your developer. In the picture it is `https://example.com/hooks/benchpress`, an invented address.
4. Look at the three **Events** tick boxes (marker 2): **Booking created**, **Booking rescheduled** and **Booking cancelled**. All three are ticked. Leave them ticked to be told about all three. Click a box to untick the news you do not need.
5. Look at the switch **Send events to this address** (marker 3). It is on. Leave it on.
6. Click **Add webhook** (marker 4) in the box. Click it once.

![Add webhook box. 1 Address that receives events, 2 the three Events tick boxes, 3 Send events to this address, 4 Add webhook.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/send-booking-news-to-another-system-02-add-box.png)

*Figure 2. The Add webhook box with an invented address.*

| Marker | What it is |
|---|---|
| 1 | **Address that receives events**: type the address from your developer |
| 2 | **Events**: the three kinds of news. All are ticked |
| 3 | **Send events to this address**: the switch. Leave it on |
| 4 | **Add webhook**: click once to save (step 6) |

7. A box named **Copy your signing secret** opens (Figure 3). It holds a private code for your developer. Click **Copy** (marker 1) and paste the code into a safe place, such as your password manager. Send it to your developer.
8. Click **I have saved it** (marker 2). The box closes and the new webhook shows on the card.

> **Warning.** The box says: "This is the only time the secret is shown." Copy it before you click **I have saved it**. If you lose it, click **Rotate secret** on the webhook to get a new one, and give the new one to your developer.

![Copy your signing secret box. 1 Copy, 2 I have saved it. The secret itself is hidden.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/send-booking-news-to-another-system-03-secret-box.png)

*Figure 3. The signing secret box. The code is hidden in this picture.*

| Marker | What it is |
|---|---|
| 1 | **Copy**: click it to copy the code (step 7) |
| 2 | **I have saved it**: click it after you stored the code (step 8) |

9. Click **Send test** (marker 1 in Figure 4) on your webhook. Figure 4 was taken on the practice webhook that was already in the list. Yours looks the same. A line appears in the webhook, over the buttons (marker 2). When it works it says "Test sent. The receiver answered with status 200."

![Webhooks card after Send test. 1 Send test, 2 the result line Test sent.](https://raw.githubusercontent.com/wiki/Venkateshvenki404224/benchpress_scheduler/images/admin/send-booking-news-to-another-system-04-send-test.png)

*Figure 4. The result of Send test. The address is hidden in this picture.*

| Marker | What it is |
|---|---|
| 1 | **Send test**: click it to send one practice message (step 9) |
| 2 | The result line: "Test sent. ..." means the other system answered |

> **Tip.** Each webhook also has **Edit** to change its address or events, and **Delete** to remove it. **Delete** stops the news at once.

## What you should see

You see the **Webhooks** card with your new webhook marked **On**, and the status at the top right counts it. The number goes up by one when you add a webhook.

**Check yourself.** Did **Send test** say "Test sent"? Then the other system answered. Ask your developer to confirm that the practice message arrived. Then open [Check what was sent, in the Integration log](Check-what-was-sent-in-the-Integration-log): the test shows there as **Webhook** with the status **Sent**.

## If something goes wrong

**The test result does not say "Test sent".**

The other system did not answer, or answered with an error. Check the address with your developer, then click **Send test** again.

**The box says "Use an https address. http is accepted only for a local receiver on a test site."**

The address starts with `http://`, or points at a computer inside your own network. Ask your developer for an address that starts with `https://` and can be reached from the internet. Type it and click **Add webhook** again.

**The signing secret box has closed and you did not copy the code.**

Click **Rotate secret** on the webhook. A new box opens with a new code. Copy it and click **I have saved it**. Give the new code to your developer.

If it still does not work, ask your Benchpress contact.

## What to do next

- [Check what was sent, in the Integration log](Check-what-was-sent-in-the-Integration-log)
- [See what is connected](See-what-is-connected)
- [All pages of this guide](Home)

*The people, names and links in the pictures are invented. They are not real.*

*Checked against Benchpress Scheduler on 2026-12-07.*
