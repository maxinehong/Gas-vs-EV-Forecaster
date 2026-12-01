# Gas vs EV Forecaster

A single-page tool for comparing what two vehicles will cost to buy and run over the years you own them, in today's Canadian dollars. Each vehicle can be gas, hybrid, plug-in hybrid or electric.

Open `index.html` in a browser, or visit the deployed site. Nothing needs to be installed.

`index.html` is the standalone web page. `gas-vs-ev-forecaster.html` is the same page without the HTML wrapper, used for the claude.ai version.

## What it does

The page walks through seven steps, one section per screen:

1. **Vehicles** – a name and powertrain for each
2. **Purchase** – sticker price, rebates and tax credits
3. **Energy use** – L/100km, kWh/100km, share of driving on electricity, share of charging at home
4. **Charging setup** – Level 2 charger, installation and rebate (one-time cost)
5. **Running costs** – maintenance, maintenance rise with age, insurance, registration and fees
6. **Driving & money** – km per year, years of ownership, discount rate, inflation, sales tax
7. **Energy prices** – gas and electricity prices and their yearly change

It then shows:

- Total cost of each vehicle in present value, and cost per km
- Break-even: when the pricier vehicle earns back its extra upfront cost
- ROI and IRR on the upfront premium
- A cumulative cost chart, a cost breakdown and a year-by-year table
- A PDF export of all inputs, results and formulas

## How it calculates

- **Upfront** = price × (1 + sales tax) − rebates + max(0, charger + installation − charger rebate)
- **Energy cost in year t** = km × (1 − electric share) × L/100km ÷ 100 × gas price(t) + km × electric share × kWh/100km ÷ 100 × electricity price(t)
- Gas and electricity prices grow at their own yearly rates. Electricity is a blend of the home and public rates, weighted by the home-charging share.
- **Maintenance(t)** = year-1 maintenance × (1 + inflation)^(t−1) × (1 + age rise)^(t−1). Insurance and fees grow with inflation.
- Every yearly cost is discounted: PV = cost ÷ (1 + discount rate)^t
- **Total cost** = upfront + the sum of discounted running costs
- **Break-even** is where the two cumulative cost curves cross, interpolated to the month
- **ROI** = (total cost of cheaper vehicle − total cost of pricier vehicle) ÷ upfront premium. **IRR** is the yearly return on the premium from lower running costs.

Depreciation, resale value, financing and income tax are not modelled. The starting values are examples, not sourced data.

## Notes

- Inputs are saved in the browser's local storage only.
- The PDF export loads jsPDF from a CDN, so it needs an internet connection.
