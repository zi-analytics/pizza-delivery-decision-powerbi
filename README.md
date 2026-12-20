# Pizza Delivery Decision: In-House Rider or Delivery Platform?

A Power BI dashboard that shows, for each hour and day type, whether your own rider or a delivery platform costs less per order.

> **Portfolio project with made-up inputs.** The orders come from a public pizza sales dataset (2015) that other sources describe as a fictional pizza place. Delivery share, rider pay, trip length and commission are my assumptions. It shows the method, not real savings.

![The Decision page](03_images/the_decision.png)

## Business question

A platform charges commission on every order. An in-house rider costs the same per hour, busy or quiet.

So which hours should go to your own rider, and which to a platform?

## Key findings

Settings: 30% delivery share, 1 rider, $15 rider pay per hour, 25% commission.

- **In-house wins at the peaks.**
  - Mon-Thu: hours 12, 13, 17, 18
  - Fri-Sat: hours 12, 13, 17 to 20
  - Sun: hours 13, 17, 18
- **Platform wins in quiet hours.** An idle rider still costs a full hour of pay.
- **Best case: Mon-Thu at 12.** In-house $6.10 per order, platform $10.96. Saving: $4.87.
- **Worst case: Sun at 12.** In-house $12.38, platform $11.89. Platform is cheaper by $0.49.
- **Rider pay decides the result, not fuel.** At $25 an hour, only Mon-Thu at 12 still favours in-house. Fuel adds $0.15 to $0.26 per delivery.
- **One rider runs out of capacity** when delivery share goes 50% and above.

## How to use it

**Page 1: The Decision**
- Move the four sliders: delivery share, riders on shift, rider hourly cost, platform commission.
- Read the verdict grid by hour (11 to 22) and day type (Mon-Thu, Fri-Sat, Sun).
- Click a cell for in-house cost, platform cost and saving per order.
- Hover over a cell for the number of orders behind it.

**Page 2: What if costs rise?**
- Change the fuel scenario and rider pay to see how the grid changes. The fuel scenario starts on BUDI95.

![What if costs rise? page](03_images/what_if_costs_rise.png)

**Colour key**

| Colour | Meaning |
|---|---|
| Gold | In-house is cheaper. Deeper gold means a bigger saving. |
| No colour | Use the platform. |
| Red | Over capacity. One rider cannot handle the orders. |

Gold bands: under $2.00, $2.00 to $3.49, $3.50 and above.

## Assumptions

| Input | Value | Source |
|---|---|---|
| Delivery share | 30% (slider 10% to 75%) | My guess. The orders data has no delivery orders. |
| Rider pay | $15 per hour (slider $8 to $25) | Placeholder |
| Platform commission | 25% of order value (slider 15% to 35%) | Unofficial estimate. Platforms do not publish it. |
| Trip | 3 km round trip, 15 minutes, 1 order per trip | Placeholder. The 30-minute promise comes from the Domino's Malaysia FAQ. The 15 + 15 split is mine. |
| Capacity | 4 orders per rider hour | Follows from the 15-minute trip |
| Fuel use | 40 km per litre | Placeholder |
| Fuel cost | Counted only if "Fuel Paid by Company" is Yes | See Data |

The $ sign is for display only. Fuel prices are ringgit figures and are not converted.

## Data

| Data | Source | Licence |
|---|---|---|
| Pizza orders, 2015 (`orders`, `order_details`, `pizzas`, `pizza_types`) | [Kaggle: Pizza Place Sales](https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales). Origin credited to Vincent Arel-Bundock (Rdatasets). | CC0 |
| Fuel prices (`fuelprice.csv`) | [data.gov.my](https://storage.data.gov.my/commodities/fuelprice.csv), weekly Malaysian prices | CC BY 4.0. Credit: data.gov.my |

- The Kaggle page does not say whether the orders are real. Treat them as made-up.
- Only the latest fuel prices are used, from when BUDI95 started. Per litre on 13 December 2026: unsubsidised RON95 RM 2.60, SKPS RM 2.05, BUDI95 RM 1.99.
- BUDI95 is meant for eligible individuals, so it may not apply to company riders.
- Full details: [`04_docs/data-sources.md`](04_docs/data-sources.md)

## Limits

- **Hours 9, 10 and 23 are hidden.** They have almost no orders (37 in total).
- **There is no Total row.** It would mix day types and hide the pattern.
- **Orders are pizza orders.** How many would be delivered is a guess.
- **In-house cost is understated.** Rider fixed costs (insurance, bike upkeep, uniforms, training) are not included.
- **Cost is not everything.** The data has no delivery time, customer reach, or late and failed deliveries.
- **No monthly saving figure.** That needs real delivery volume.

## Next steps

- Monthly saving headline, once real delivery volume is available
- Commission sensitivity chart (15% to 30%)
- Riders needed per hour and break-even commission
- One merged fuel slider
- Shift roster
- Load your own order data
- Hybrid cost model

## Repository

| Folder or file | Contents |
|---|---|
| `01_raw_datasets` | Source CSV files |
| `02_dashboard` | `Pizza_Delivery_Decision.pbix` (open in Power BI Desktop) |
| `03_images` | Dashboard screenshots |
| `04_docs` | Data sources |
| `LICENSE` | How you may use this work |

The data is saved inside the dashboard file, so it opens and works as it is. If you click Refresh in Power BI, it will show an error, because it looks for the CSV files on my computer.

## Technical notes

- **Tool:** Power BI Desktop. Fuel file filtered to price levels in Power Query.
- **Model:** orders joined to a calendar (day type) and an hour table. Sliders are what-if parameters.
- **Verdict:** in-house cost per order = rider pay ÷ orders per rider hour (+ fuel when counted). Platform cost per order = commission × average order value. Over capacity when orders per rider hour exceed 4.
- **Shading:** one DAX measure returns a colour per cell from the verdict and saving size.
- **Tooltip:** a hidden report page shows orders and orders per trading day for the hovered cell.
- **Cards:** text label measures show full numbers and the $ sign.

## Licence

The dashboard, screenshots and documentation are licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): share with credit, no commercial use, no changes. The raw data files keep their own licences (see Data above).

---

Built by Zurie Ismail, Power BI & SQL Consultant.
