# Rent Manager — handoff for Grok Build

Demo only. Fake data. Do not change the live payment rules.

## What it is

Rent Manager records rent for landlords in Uganda. The tenant pays the landlord directly by MTN MoMo, Airtel Money, or bank, then enters the house, amount, and reference. The landlord confirms the money arrived. A receipt is saved only when both match. The app does not hold the money.

Users: landlords, who sign up. Tenants and caretakers, added by hand or by a link. They only see what the landlord allows.

## Flows that matter

1. Core task: tenant sends the reference, landlord confirms, receipt opens. A mismatch is not recorded.
2. Landlord home: who has paid, who has not.
3. Onboarding: email code first, then estate, houses, tenants.
4. Detail: one payment, one house, or one tenant.
5. Notices: rent due, and a payment waiting to be confirmed.

Not a rent checkout. Search and profile can wait. The app does not work offline. A dropped connection means the confirm waits. Nothing is saved on the phone to send later.

## Look

Paper first. Blue only on the one action.

- Mark `#007AFF`, pressed `#0066D6`, white text
- Paper `#F4EFE6`, cards `#FFFFFF`
- Ink `#14221C`
- Mismatch only `#9F2D2D` (the match screen, when the two sides differ)
- Body: Inter or system sans. Headlines may stay serif.
- Corners about 16px on cards

Unpaid rent and "still owed" are ink, not red and not pink. Red means the tenant's figure and the MoMo or bank message do not match.

Copy tone: Neutral. Labels stay plain: Amount, Confirm, Receipt. Do not make it playful.

## Landlord home (already decided)

Kira Gardens. Demo Landlord · LND-0016.

- November 2026 rent collected: UGX 1,980,000
- 55% · UGX 3,590,000 expected · 4 of 8 paid
- One card: "2 payments to confirm." One button: Review. It opens the match screen.
- Still owed 1,610,000. Houses 9 · 1 vacant.
- Not yet paid: Grace Akello A4 380,000, Moses Kato B3 600,000.
- The other two of the eight are the ones waiting to be confirmed, not extra unpaid names.

The confirm stays a deliberate tap after the landlord has checked the message. Do not add a new way to pay, and do not show one landlord another landlord's houses.

## Where to look

Working prototype of this pass: https://apex-palm-storm-comet.grok.me/prototype.html

Switch Landlord, Tenant, and Caretaker at the top. Keep every existing step. Change layout and color only.
