# Digital product platforms compared: fees, payments, tax and data ownership

This dataset compares ten ways to sell digital downloads online, using only what each platform's own pages said on 23 December 2026. It shows the monthly cost, the fee on each sale, the payment providers you can use, who counts as the seller and what you can take with you if you leave.

The pattern in the data is that platforms acting as the merchant of record, such as Gumroad and Lemon Squeezy, take a percentage of every sale and handle sales tax and VAT for you. Platforms where you are the seller, such as Sellfy and Djangify, charge a monthly or one-off cost instead and leave the tax with you. Which one costs less depends on how much you sell and on whether you want the platform or yourself to carry the tax.

## Who made this

I build Djangify, so two of the ten rows describe my own product and you should read the whole table with that in mind. Every figure comes from the source pages listed in `platforms.csv`, each row carries the date it was checked, and anything I could not find is marked "not stated" instead of being filled in from memory.

## The short version

| Platform | Hosting | Monthly cost | Fee per sale | Seller of record |
|---|---|---|---|---|
| Gumroad | Hosted | No monthly fee | 10% + $0.50 (30% via Discover) | Platform |
| Payhip | Hosted | $0, $29 or $99 | 5%, 2% or 0% by plan | Not stated |
| Lemon Squeezy | Hosted | $0 | 5% + 50 cents, plus extras | Platform (closing 31 March 2027) |
| Sellfy | Hosted | $22 to $119 (billed yearly) | 0% from Sellfy, plus Stripe or PayPal fees | Seller |
| Podia | Hosted | $42 to $150 (billed yearly) | 5% on the lowest plan, none above | Not stated |
| Stan Store | Hosted | $29 to $299 | 0% stated, processing fees not stated | Not stated |
| Shopify | Hosted | £19 to £259 (billed yearly) | 2% to 1.3% + 25p by plan, plus gateway fees | Not stated |
| WooCommerce | Self-hosted | Free plugin, you pay for hosting | 0% platform fee, gateway fees apply | Not stated |
| Djangify Managed Hosting | Hosted by Djangify | £9.99 or £17 | None from Djangify, Stripe fees apply | Site owner |
| Djangify Self-Hosted | Self-hosted | £197 once, plus your server | None from Djangify, Stripe fees apply | Site owner |

The full data, with payment providers, tax handling, custom domains, file limits and data export for every platform, is in [`platforms.csv`](platforms.csv). A sortable version of the same file is in `index.html`.

Prices are the standard prices shown on each platform's pages at the time of checking, never sale prices, and they change, so read the platform's own page before you decide.

## How to read the seller of record column

A merchant of record is the business that legally sells the product to the buyer, which makes it responsible for collecting and paying sales tax and VAT. Gumroad and Lemon Squeezy both state that they act in that role, and Sellfy states that it does not.

On Djangify every site belongs to its owner, who connects their own Stripe account, so the buyer pays the owner directly and the owner is the seller. Djangify never holds or passes on the money and is not a merchant, which means it does not collect or pay tax for anyone, and the owner is in the same position as anyone selling from a site they run themselves. That is a real trade: the owner has to register, charge and report tax where the rules require it, and the Djangify checkout does not calculate VAT by the buyer's location. Djangify's [page on digital products and EU VAT](https://www.djangify.com/docs/digital-products-and-eu-vat-what-european-sellers/?utm_source=github) sets out what an owner needs to arrange.

## What Djangify does not offer

Djangify takes payments through Stripe only, supports PDF, ePub and ZIP files for product downloads, and does not offer subscriptions, pay what you want or software activation keys. If you rely on any of those, one of the hosted platforms above may suit you better.

## What is not in the data

Etsy is not included because its fees page refused automated access when I tried to read it, so I have no figure from its own pages. Other platforms such as Kajabi, Teachable and SamCart are not included either, and Shopify's row uses the UK pricing page only. A cell that says "not stated" or "not found" means the pages I read did not say, which is different from the platform not offering the feature.

## Columns in platforms.csv

| Column | What it holds |
|---|---|
| `platform` | The platform or product name |
| `hosting_model` | Hosted, or self-hosted software you run yourself |
| `monthly_cost` | Plan prices as shown on the platform's pages |
| `fee_per_sale` | What the platform takes on each sale, and any processor fee it mentions |
| `payment_providers` | The payment providers sellers can use |
| `seller_of_record` | Who is the legal seller: the platform, the seller, or not stated |
| `sales_tax_and_vat` | What the platform says it does about sales tax and VAT |
| `custom_domain` | Whether you can sell on your own domain, and on which plan |
| `digital_file_limits` | File size, file type and storage limits for digital products |
| `customer_data_export` | Whether you can export your customers or orders |
| `notes` | Plan limits and anything else a reader should know |
| `source_urls` | The pages each figure was read from |
| `date_checked` | The date the pages were read |

## Corrections

If a figure is out of date or wrong, open an issue with the page address and the date you saw it, or send a pull request that changes `platforms.csv`. I would rather have a correction than a wrong number sitting in a table people quote.

## Related

- [Software You Own vs Rented Platforms](https://www.djangify.com/blog/software-you-own-vs-rented-platforms-where-should-you-build-your-business-hub/?utm_source=github)
- [How to Sell Digital Downloads Without Paying Platform Fees](https://www.djangify.com/blog/how-to-sell-digital-downloads-without-paying-platform-fees/?utm_source=github)
- [A Lemon Squeezy Alternative for Downloads, Before It Closes in March 2027](https://www.djangify.com/blog/a-lemon-squeezy-alternative-for-downloads-before-it-closes-in-march-2027/?utm_source=github)
- [Platform Cost Calculator](https://www.djangify.com/tools/how-much-are-your-platform-fees-costing-you/?utm_source=github), which shows what a subscription costs over 1, 3, 5 and 10 years

## Reuse

This dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy and reuse it, including for commercial work, as long as you credit Djangify (https://www.djangify.com/) and link back to this repository.

Last checked: 23 December 2026.
