# Ice Cream Shop Queue System
A real-time, two-screen order queue system built with **HTML, CSS, JavaScript, and Firebase Realtime Database**. Orders placed at the counter appear on the kitchen display immediately—no manual refresh or custom backend server required.

> ### Live Demo (Open Both Links Side-by-Side)
> * **Counter / Order Screen:** [https://icecream-shop-queue.web.app/table.html](https://icecream-shop-queue.web.app/table.html)
> * **Kitchen / Queue Screen:** [https://icecream-shop-queue.web.app/kitchen.html](https://icecream-shop-queue.web.app/kitchen.html)

---

## Screenshots
### Counter / Order Screen (`table.html`)
<a href="https://icecream-shop-queue.web.app/table.html"><img src="screenshots/counter.png" width="100%" alt="Counter Screen"></a>

### Kitchen Queue Screen (`kitchen.html`)
<a href="https://icecream-shop-queue.web.app/kitchen.html"><img src="screenshots/kitchen.png" width="100%" alt="Kitchen Screen"></a>
---

## How to Use
1. **Launch Both Screens:** Open `table.html` on the counter tablet/browser and `kitchen.html` on the kitchen display (or open both live URLs side-by-side to test).
2. **Build an Order (`table.html`):**
  - Switch between **Ice Cream**, **Milkshake**, and **Sundae** tabs.
  - Tap flavors/items to add them to **Current Cart**.
  - Click a cart item to set it as the active `TARGET`, then attach add-ons (such as Choco Chips, Roasted Nuts, or Extra Scoop) directly to that item.
  - Adjust quantities with `+` / `-`, add an optional preparation note, check **Total Bill**, and click **SEND TO KITCHEN**.
3. **Real-Time Dispatch (`kitchen.html`):**
  - Incoming orders appear automatically in queue order with item-linked add-ons and timestamps.
  - The top order is highlighted as `QUEUE #1 (NEXT)` with **COMPLETE ORDER**.
  - Clicking **COMPLETE ORDER** removes the finished order and promotes the rest of the queue in real time.

---

## Project Structure
- **`table.html`** – Counter billing and order-entry interface.
- **`kitchen.html`** – Live kitchen queue board with completion controls.
- **`firebase-config.js`** – Client-side Firebase SDK configuration connecting both screens to the same Realtime Database.
- **`firebase.json`** – Firebase Hosting configuration for static deployment.
- **`screenshots/counter.png`** – Counter screen screenshot showing multi-item cart and linked add-ons.
- **`screenshots/kitchen.png`** – Kitchen queue screenshot showing active and waiting orders.

---

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript
- **Database:** Firebase Realtime Database
- **Hosting:** Firebase Hosting (Spark Free Tier)

---

## Running Locally
Because the app uses Firebase browser modules, serve it over HTTP rather than opening files via `file://`:
```bash
git clone https://github.com/Jenilpatadiya/icecream-cloud-kitchen.git
cd icecream-cloud-kitchen