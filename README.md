# Mortgage Calculator

A single-file, no-dependency mortgage calculator for home buyers. Open `index.html` in a browser and it works. Everything runs locally; nothing you type is sent anywhere.

## Features

- Monthly payment: principal and interest, property tax, home insurance, and HOA fees
- Down payment entered as a dollar amount, with the equivalent percentage shown
- Rate comparison table: monthly payment at rates in 0.125% steps (±0.625%) around your rate
- Cash needed at closing (down payment plus closing costs), total interest, and total cost
- First-year amortization schedule
- Discount points analysis: break-even point and net savings over a time window
- Comma formatting on dollar fields

## Usage

1. Download or clone this repo.
2. Open `index.html` in any modern browser.

To host it free, enable GitHub Pages (Settings > Pages > deploy from the `main` branch, root folder).

## Assumptions

- 30-year fixed-rate loan
- Property tax, insurance, and HOA are entered by you and held constant
- No PMI, so a down payment under 20% will understate your real payment

## Notes

- The page loads the Playfair Display and DM Mono fonts from Google Fonts. Offline, it falls back to system fonts.
- Results are estimates for planning, not financial advice. Confirm numbers with your lender.

## License

MIT. See [LICENSE](LICENSE).
