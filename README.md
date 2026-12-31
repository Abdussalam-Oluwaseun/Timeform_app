# Timeform Watch Sales App

A Microsoft Fabric app that pairs a browsable watch collection with an interactive sales dashboard, covering 12 smartwatches and six months of orders.

**Which watches and brands drive sales across the collection?**

![Sales dashboard with revenue, units, orders and average order value](docs/screenshots/dashboard.webp)

> The figures are sample sales data for January to June 2024. They do not describe the real sales of any brand shown.

## Key findings

- 305 orders brought in $140,851 from 627 watches, an average of $462 an order.
- Fossil led with 19.8% of revenue. It is also the only brand with two models in the range.
- The Fossil M6 was the best-selling model by revenue, at about $15,000.
- Men's and women's watches earned almost the same, 51% and 49% of revenue, although men's sold 97 more units.
- April was the strongest month, at $26,259, and May the weakest, at $20,157.

## Screenshots

**Revenue by brand**

![Bar chart of revenue by brand, led by Fossil](docs/screenshots/revenue-by-brand.webp)

**Product performance**

![Sales figures and monthly revenue for one watch](docs/screenshots/product.webp)

**Watch collection**

![Carousel of watches with price and sales](docs/screenshots/collection.webp)

## How it works

- **Collection:** browse the watches, filter by men's or women's, and open any model.
- **Performance:** see one watch's units, revenue, orders and monthly trend.
- **Dashboard:** see the whole catalogue. Selecting a brand, a month or a collection in one chart filters the others.
- **Live figures:** DAX queries read the numbers from a Power BI semantic model.

**Built with** Microsoft Fabric, Power BI, DAX, React, TypeScript and Tailwind CSS, starting from Microsoft's Fabric Apps analytics template.

## Where to look

| Path | Contents |
| --- | --- |
| `src/features/` | The collection, performance and dashboard pages |
| `src/queries/` | DAX queries and chart definitions |
| `src/lib/cross-filter.ts` | How a selection in one chart filters the others |
| `fabric.yaml` | The semantic model connection |

## Running it

You need Node.js 22, and a Fabric account with access to a matching semantic model. The dataset and the model are not included in this repository. To use your own copy, change `workspaceId` and `itemId` in `fabric.yaml`, then deploy the app to your workspace.

```sh
npm install
npx rayfin login
npx rayfin up
npm run dev
```

The app only opens inside the Fabric portal. To preview local changes, open the deployed app there and add `&devUri=http://localhost:5173` to the address.

Run the tests with `npm test`.

## Author

Abdussalam Abdulmujeeb, COGENT bi: [GitHub](https://github.com/Abdussalam-Oluwaseun) · [LinkedIn](https://www.linkedin.com/in/abdussalamabdulmujeeb/)

The template code is under the [MIT License](LICENSE), copyright Microsoft Corporation.
