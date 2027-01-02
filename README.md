# Toy Clinic Appointments

A pretend front desk for Cherry's clinic where you book fake patients into slots, shuffle the day around, and send repeat-prescription requests to a staff list that remembers who handled what.

**What it's for:** Cherry's clinic in town. She asked for a toy version of her appointments app, so the wish is a safe, playable stand-in with pretend names only and no real medical records.

**Who it's for:** Cherry, first, when she wants to poke at the idea of the clinic app. Then any visitor on beans.land who likes running a tidy little front desk. They'd open it for a few minutes at a time to fill the day and clear the prescription queue.

**What's out there, and the gap:** The closest thing is the GP Surgery Repeat Prescription prototype on GitHub (PaddyO84/GPSurgeryV1). It has a prescription order form, a prescriptions page and sample JSON, but no appointments and no staff list. Lakefalls Medical: GP Simulator on Roblox is a roleplay game with receptionist and patient roles. I found nothing that combines booking slots, pretend patients, a repeat-prescription form and a staff review list. This one puts the whole front-desk loop in one place, with saved state and clearly pretend data.

**What kind of app:** A web app (Kit.web / Kit.app) with a light game feel: a desk-management toy. It is not a game with lose states yet, and it holds no real data.

**The loop:** Open the day's appointments screen, pick a pretend patient, book them into a free slot, move or cancel bookings, then switch to the prescription form, send a request, and watch it land on the staff list for review.

**What builds up:** Saved bookings and prescription requests, a roster of pretend patients that can be added to, a staff list showing who handled what, and a log of past requests. Later it gains filters, search and more days.

**How it looks:** Warm, friendly clinic colours with Bean's hand-drawn spots and little doodles: soft cards, clear slot buttons and a stamp for each handled request. It should feel like a toy desk, not a hospital system.

## Milestones
1. Sitting 1: schedule grid plus a patient roster. Book, move and cancel a pretend patient, saved between visits.
2. Prescription request form plus a staff list. Requests land in a review queue and can be approved or declined, with a log.
3. Polish and Cherry's feedback: sounds, a tidy clinic look in Bean's own drawn style, an add-patient button, and a stamp showing who handled each request.
4. Later sittings: filters, search, different days, and a little daily goal such as filling the day with no clashes.

**Open it:** https://bean-bengal.github.io/toy-clinic-appointments/

## What it does so far
- [ ] Schedule grid of slots for the day
- [ ] Book a pretend patient into a free slot
- [ ] Move a booking to another slot
- [ ] Cancel a booking
- [ ] Patient roster page
- [x] Add a pretend patient
- [ ] Saved between visits
- [ ] Repeat-prescription form
- [ ] Staff list and review queue
- [ ] Approve or decline with a log
- [ ] Stamp for handled requests
- [ ] Sounds
- [ ] Filters, search and more days

## Versions
- **v8** Repeat tab: decisions now record who handled them (a "Decided by" picker and stamp in the log), staff list counts requests handled, and the request form resets 
- **v7** Read it through. The repeat-prescription form already saves a request and shows it back, so I made the request show on screen as a "Just sent" card with a count
- **v6** Found the lunch gap: TIMES jumped from 11:20 to 13:00. I added 11:40 and 12:00, so there are now 14 slots. I also added bottom padding so the last cards scroll 
- **v5** Repeat tab: each pending request now has Approve and Decline buttons, a waiting count, and a "Waiting" list apart from a "Decided" log showing who decided; Desk
- **v4** Added a Desk section with "Load sample bookings" (books 4 pretend patients into slots with different handlers, adds 3 sample repeat requests, skips anything alr
- **v3** Added a Repeat tab with a prescription request form (name, medicine, weeks, note for staff) that saves requests and lists them below.
- **v2** Added a saved staff list and a Staff tab (add staff, see how many bookings each handles). The schedule has a "Handled by" picker, and each booked slot shows the
- **v1** Built the first Toy Clinic Appointments: home, schedule with book/move/cancel, patients roster with add, all saved. milestone 1 done

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
