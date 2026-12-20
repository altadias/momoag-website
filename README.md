# Momo Agency website

Responsive bilingual (English / Portuguese) single-page website.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive styling
- `script.js` — language toggle, mobile navigation, and contact form behavior

## Preview locally
Open `index.html` in a browser.

## Contact form setup
The form is prepared for Formspree. In `script.js`, set:
```js
const formspreeEndpoint = "https://formspree.io/f/YOUR_FORM_ID";
```
Until an endpoint is configured, submitting the form opens a prefilled email draft addressed to `hello@momoag.com`. This fallback depends on the visitor having an email app configured.

Before publishing:
1. Configure and test the form endpoint.
2. Add a real privacy policy URL and update the consent wording if needed.
3. Confirm `hello@momoag.com` is the correct public contact address.
4. Review all copy and service scope to ensure it matches the services Momo currently provides.
5. Replace the CSS-built abstract illustration with real brand photography if desired.

No build tools or frameworks are required.
