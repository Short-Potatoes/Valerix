# Valerix

![An order travels from the shopper to the stock service, which is slowed down on purpose](docs/images/cover.jpg)

The part of an online shop you don't see: it takes orders and keeps the stock right, even when pieces of it break.

Built by a team of three for the BUET CSE Fest 2026 hackathon.

## The problem

When you press "Buy", two things must happen: the order is saved and the stock goes down. In a real shop these are two separate programs talking over a network, and the network is not always kind:

- **The reply comes late.** Should the shop ask again, or give up?
- **It asks again.** Now the same item might be taken off the shelf twice.
- **The reply never comes.** The item was set aside, but the order never finds out.

## The solution

Three small services, where orders and stock each have their own database:

| Service | What it does |
|---|---|
| API gateway | The front door. Passes each request to the right service |
| Order service | Takes the order and asks for the stock |
| Inventory service | Checks the stock, sets items aside, and remembers every request |

## The thinking behind it

- **Break it on purpose.** You can't trust a safety net you never fall into. Every 4th stock request is made 5 seconds late, and every 5th one succeeds but answers "error".
- **Give every request a number.** If the same number comes in twice, the stock service gives the same answer again and leaves the stock alone. That makes asking again safe.
- **Ask before giving up.** If two tries fail, the order service asks one more question: "Did you already set this aside?"
- **Don't make the shopper wait.** The order service waits 1.5 seconds for an answer, not 5.

## The results

We sent 28 orders for the same item, one after another, with both faults switched on:

| | |
|---|---|
| Orders confirmed | 28 of 28 |
| Stock before and after | 30 → 2, exactly 28 fewer |
| Slowest order | 1.5 seconds |

The faults fired 20 times during the whole run, which also had 4 orders from the page below. No order was lost and nothing was sold twice.

![Control panel with service health, order buttons and a log of four confirmed orders](docs/images/control-panel.jpg)

There are also 9 automatic tests: run `npm test` inside `services/order-service` or `services/inventory-service`.

## Run it

With [Docker](https://www.docker.com/products/docker-desktop/):

```bash
git clone https://github.com/Short-Potatoes/Valerix.git
cd Valerix
docker compose up --build
```

1. Open `http://localhost:8080`. Ports 3000, 5000, 5432, 5433, 6001 and 8080 must be free.
2. Change **API Base URL** to `http://localhost:3000`. The address filled in is our old server, which is switched off.
3. Press **Check Health**, then **Gremlin Test (x4)** to send four orders at once.

The faults are on from the start. To turn them off, set `GREMLIN_ENABLED` and `GHOST_ENABLED` to `false` in `docker-compose.yml`.

## What you can call

All addresses go through the gateway at `http://localhost:3000`.

| Address | What it does |
|---|---|
| `POST` `/orders` | Place an order |
| `POST` `/inventory/reserve` | Set items aside without an order |
| `GET` `/inventory/reserve/status?reservationId=…` | Was this request already handled? |
| `POST` `/inventory/add` | Add stock |
| `GET` `/orders/health`, `/inventory/health` | Is the service connected to its database? |
| `GET` `/metrics` | Numbers for Prometheus |

## Where things are

```
client/      The control panel (plain HTML, CSS and JavaScript)
services/    API gateway, order service, inventory service, and their tests
databases/   Tables and sample products
k8s/         Files for running it on Kubernetes (optional)
docs/        More about the design
```

## Limits

- If the stock was set aside but all three attempts get no answer, the order is marked as failed and the item is not put back.
- Kafka messages between the services were planned. The files are here, but switched off.
- `auth-service` is an empty placeholder. There is no login.

## Team

[Pritom Biswas](https://github.com/Pritom2357), [Epshita Jahan](https://github.com/laurefindele-o-catto) and [Khandoker Md Tanjinul Islam](https://github.com/Lucius-40).
