# Full-stack developer

Full-stack developer experienced in MedTech and EdTech domains.
React / Next.js on the front, Node.js and FastAPI with PostgreSQL on the back.

Based in Yerevan (UTC+4) | open to full-time contract work. I invoice directly from Armenia.

---

## Main stack

|  |  |  |  |  |  |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://skillicons.dev/icons?i=ts" width="42" /><br>TypeScript | <img src="https://skillicons.dev/icons?i=js" width="42" /><br>JavaScript | <img src="https://skillicons.dev/icons?i=react" width="42" /><br>React | <img src="https://skillicons.dev/icons?i=nextjs" width="42" /><br>Next.js | <img src="https://skillicons.dev/icons?i=nodejs" width="42" /><br>Node.js | <img src="https://skillicons.dev/icons?i=express" width="42" /><br>Express |
| <img src="https://skillicons.dev/icons?i=py" width="42" /><br>Python | <img src="https://skillicons.dev/icons?i=fastapi" width="42" /><br>FastAPI | <img src="https://skillicons.dev/icons?i=postgres" width="42" /><br>PostgreSQL | <img src="https://skillicons.dev/icons?i=redux" width="42" /><br>Redux | <img src="https://skillicons.dev/icons?i=git" width="42" /><br>Git | <img src="https://skillicons.dev/icons?i=docker" width="42" /><br>Docker |

## Also worked with

|  |  |  |  |  |
|:-:|:-:|:-:|:-:|:-:|
| <img src="https://skillicons.dev/icons?i=nestjs" width="42" /><br>NestJS | <img src="https://skillicons.dev/icons?i=materialui" width="42" /><br>Material UI | <img src="https://skillicons.dev/icons?i=jest" width="42" /><br>Jest | <img src="https://skillicons.dev/icons?i=vite" width="42" /><br>Vite | <img src="https://skillicons.dev/icons?i=figma" width="42" /><br>Figma |

---

## Selected projects

### [tenant-shop](https://github.com/XeiTon8/tenant-shop)
A multi-business saleshop. One server hosts many independent shops (tenants). Cashiers record
sales, admins see revenue and margin. 

**Stack:** Node.js, Express, TypeScript, MongoDB, React, Zustand, JWT, Docker

**Setup:** `docker compose up` + seed script. No hosted demo yet (coming soon).

**Worth a look:**
- [`DECISIONS.md`](https://github.com/XeiTon8/tenant-shop/blob/main/DECISIONS.md): why each tradeoff was made.
- [`routes/orders.ts`](https://github.com/XeiTon8/tenant-shop/blob/main/server/src/routes/orders.ts):
  stock drops via a conditional `updateOne` with `stock: { $gte: qty }`, so check-and-write is
  one atomic operation. Two cashiers race condition case: one wins, the other gets a 409 and naming the product
- [`routes/products.ts`](https://github.com/XeiTon8/tenant-shop/blob/main/server/src/routes/products.ts)
  + [`routes/reports.ts`](https://github.com/XeiTon8/tenant-shop/blob/main/server/src/routes/reports.ts):
  `costPrice` is stripped in the Mongo projection for cashiers, never written to the order, and
  only rejoined via `$lookup` in the admin-only report. 

### [car-parser](https://github.com/xeiton8/car-parser)
A parser that gets used car listings from Encar (Korea's largest used car marketplace), stores them in Postgres, and shows them in a React frontend.

**Stack:** Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, React, TypeScript, Vite

**Live:** https://xeiton8.github.io/car-parser/ (frontend only, runs on a saved snapshot)

**Worth a look:**
- [`parsers/encar.py`](https://github.com/XeiTon8/car-parser/blob/main/backend/app/parsers/encar.py):
  scraping without getting blocked: 5 requests in flight, exponential backoff on failures,
  and every row parsed defensively so one malformed listing doesn't kill the whole run
- [`repositories/car_repo.py`](https://github.com/XeiTon8/car-parser/blob/main/backend/app/repositories/car_repo.py):
  the same car reappears daily with a new price, so the entire batch goes in as a single
  `ON CONFLICT DO UPDATE` keyed on Encar's listing id. This allows to update data without creating duplicates
- [`services/`](https://github.com/XeiTon8/car-parser/tree/main/backend/app/services) +
  [`repositories/`](https://github.com/XeiTon8/car-parser/tree/main/backend/app/repositories):
  routes never touch the database and the parser doesn't know Postgres exists,
  so adding a second marketplace will just require a new file, not full code rewrite.
