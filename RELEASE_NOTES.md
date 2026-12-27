# SeatView demo: Release notes

## v0.1.2 (December 27, 2026)

- **"Find seats together" stays at your price.** If the row has too few free seats next to each other, the search now looks only at seats in the same price category, nearest first, and says so. If there are none at that price, it tells you and offers to pick seats one by one instead of moving you to dearer seats.

## v0.1.1 (December 26, 2026)

Fixes from the first round of phone testing (iPhone 14, iPhone 17, iPhone 18 Ultra, Galaxy A52, Xiaomi Note 14, Redmi Note 12).

### What changed

- **Back to the plan is clearer.** The button in the seat view now reads "Plan sale" with an arrow, and the phone's own back button returns to the plan instead of leaving the page.
- **Your seats are no longer lost by accident.** Tapping a seat elsewhere while a group is chosen moved the whole group without a word. It now says so and offers "Vrati" (undo) or "Zadrži i prethodna" (keep the earlier seats and add this one). Switching back to "Jedno do drugog" can be undone the same way.
- **Taken seats are marked with a cross** in the seat view, next to the word "Zauzeto". In the hall they stay folded.
- **The plan follows you across levels.** Walking from the balcony to the stalls and choosing a seat there now shows the stalls when you return to the plan.

### Under the hood

- three.js 0.170 to 0.188. One seat shader needed a fix for the new version; without it seats and people were not drawn.
- `npm run verify` runs every check before a release. The browser test waits for the show-details panel before dragging it.

## v0.1.0 (December 26, 2026)

First public version. See the stage from your seat before you buy a ticket.

### What you can do

- **Explore the hall in 3D.** A fictional theater with 498 numbered seats, stalls and a balcony. Drag to turn it, pinch to zoom.
- **Take a seat.** Tap a free seat, then tap it again or press "Sedi ovde" (Sit here).
- **Look around by moving your phone.** Once you are seated, the view follows the phone. You can also use your finger.
- **Glide through the hall.** Swipe or use the arrows to move to the next seat or another row.
- **Choose up to 6 seats.** The counter finds free seats next to each other, or you can pick each one yourself.
- **See prices and availability.** Color shows the price category, and taken seats are folded.

### Good to know

- The show, prices and availability are invented. Nothing is reserved or charged.
- The view from the seat is a simulation.
- On slower phones the audience switches to a simpler look automatically.
- The interface is in Serbian.

### Known limitations

- Looking around by moving the phone is confirmed on a Samsung Galaxy S26 Ultra. Other phones have not been tested. It works only over an https link, and some browsers ask for permission.
- Safari and Firefox have not been tested.
- A browser with 3D support (WebGL) is required.
- The look of the hall, seats and people is not final.

### Coming next

- More realistic materials and lighting
- 2D seat map
- Two stage setups
- Connection to a ticket sales site
