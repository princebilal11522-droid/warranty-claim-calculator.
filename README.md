# Warranty Claim Calculator

A free, simple web tool for automotive warranty administrators and service advisors. It does three things:

- **Checks warranty eligibility.** Enter the warranty start date, repair date and mileage, and it tells you whether the vehicle is still covered by time and km.
- **Totals the claim.** It adds up labour (hours × rate), parts, parts handling, sublet and VAT.
- **Writes a claim summary.** You get a clean text summary to copy into an email, a claim system or a report.

Everything runs in your browser. No data is saved or sent anywhere.

## Live demo

👉 **https://princebilal11522-droid.github.io/warranty-claim-calculator/**

## How to use

1. Fill in the vehicle details and warranty terms (the defaults are 5 years / 100,000 km).
2. Add a labour line for each operation (operation code, description, hours).
3. Add the parts used (part number, quantity, unit price).
4. Add any sublet cost and set the VAT rate (default 15%).
5. Click **Copy summary** or **Print**.

## Features

- Supports SAR, AED, PKR, USD and EUR
- Add or remove as many labour and parts lines as you need
- Flags out-of-warranty vehicles and suggests a goodwill request
- Print-friendly layout
- Works on mobile

## Built with

Plain HTML, CSS and JavaScript in a single file (`index.html`), with no installation needed.

## About

Built by **Bilal Ali Javed**, a warranty controller with hands-on experience in Stellantis/Peugeot warranty administration, to make day-to-day claim preparation faster.

## License

MIT License. See [LICENSE](LICENSE). Free to use and adapt.
