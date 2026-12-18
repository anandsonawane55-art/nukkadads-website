NUKKADADS WEBSITE - SOURCE CODE

FILES
- index.html: website structure and content
- style.css: responsive visual design
- script.js: estimate calculator, UPI QR and booking request flow

RUN
1. Keep all three files in the same folder.
2. Open index.html in a modern browser.
3. An internet connection is required for Google Fonts and the QRCode.js CDN library.

IMPORTANT BUSINESS SETUP
1. Open script.js.
2. Find BUSINESS_UPI_ID = "YOUR_UPI_ID@bank";
3. Replace it with your own verified business UPI ID, for example "businessname@okaxis".
4. Optionally change BUSINESS_UPI_NAME to your registered payee name.
5. Save and reload the website.

PAYMENT / BOOKING LIMITATIONS
- The page creates a UPI payment URI and QR for the configured UPI ID and the displayed 10% indicative advance.
- UPI payment is NOT automatically verified.
- Customer-entered UTR is only a claim. Check the transaction in your bank/UPI app before confirming a booking.
- This is a front-end website only. It does not securely store enquiries, send notifications, issue receipts, reserve inventory, or connect to a payment gateway.
- For production use, add a secure backend/database, server-side validation, payment gateway or verified bank webhook, privacy policy, terms, and admin dashboard.
- Final prices, taxes, delivery, print specifications, artwork and availability must be confirmed in writing.
- Product rates currently used: tea cup ₹1.50/unit, pani puri bowl ₹2.00/unit, vada pav bag ₹2.50/unit. Confirm these before publishing.

No UPI ID, phone number, address or business contact details have been invented.
