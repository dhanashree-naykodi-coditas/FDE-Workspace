# dabba-web

Web screens for Dabba, a marketplace that connects home cooks with office workers and students for daily home-cooked meals on a monthly subscription. React, Vite and TypeScript. One app with a screen set for each role: customer, cook, rider, and staff (operations, lead, administrator and finance).

**Local test only.** It talks to the local `dabba-backend` API and nothing else. Fake data, no real money, no real messages.

## Run

Start the backend first (see `dabba-backend/README.md`): database, `npm run migrate`, `npm run seed`, then `npm run serve` with `DABBA_ENV=local` (API on http://localhost:8787).

```powershell
npm install
npm run dev            # http://localhost:5173
npm run typecheck
npm run build
```

Set `VITE_API` to use another API address.

## Signing in

Enter a phone number, then the code. No message is sent anywhere: the code appears in the boxed **Test handset** panel under the sign-in form. Staff roles are asked for a second code after the first. Seeded test phones (customer, cook, rider, operations, lead, finance, administrator) are listed in `dabba-backend/README.md`. A new customer can also create an account from the sign-in page.

Which screens you get depends on your role: customer, cook, rider, or staff (a staff user sees only the tabs for the roles she holds).

## Screens

| Role | Screens |
|---|---|
| Customer | Subscribe (address, cook list, plan, pretend payment), My meals (balance, coming meals with skip, pause, send a meal to another address, report a meal with photos), My diet, Notices |
| Cook | Today (meals and diets, ready mark), Weekly menu, Meals and price (capacity per weekday, price, days off), My kitchen (profile, diets, replacement opt-in) |
| Rider | Today's stops in order: pick up, delivered, left at reception, could not deliver, returned, steel-box counts |
| Operations, lead, administrator | Today (numbers, capacity shortfall, alert inbox), Cases, Cooks, Deliveries (assign riders, invite and activate riders) |
| Finance, lead, administrator | Finance (month totals, differences, close month, payout run, ledger) |
| All staff | Settings (every setting, "not set" marked; only an administrator can change) |

## Local test controls

These are boxed and labelled "test" and call routes that exist only in the local backend: the test handset (sign-in codes), the pretend payment provider (payment succeeds or fails), and the pretend photo reference for "left at reception".

## Not built yet

Staff screens for refund requests, manual allocation, exception approval, contest review, incident records and role assignment. Rider app extras: the day saved on the phone, wiping it at day end, a "not sent, retrying" status, a real camera and live location. The pause, report and notices screens, and several save buttons, were typechecked and covered by backend tests but not clicked through in a browser.
