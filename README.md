# GriidAI Academy — Egypt

Arabic and English course landing page.

- Arabic: https://abdelrahmanembaby-oss.github.io/coures/
- English: https://abdelrahmanembaby-oss.github.io/coures/en.html

The language switch preserves form details within the current browser session.
Images, styles and scripts are embedded in each HTML file; no build is required.

## Registration

The application form sends registrations to the course Google Apps Script endpoint. The server saves all fields to the course Google Sheet, calculates the amount due from the category and registration date, and sends the approved applicant confirmation and administrator notification. The page confirms receipt only after the server verifies the saved row. Repeated submission of the same request ID does not duplicate the registration or notifications.

Applicant confirmation is Arabic; administrator notification is English. Receipt of an application does not confirm admission, a reserved seat or payment.

## Hosting

GitHub Pages serves the root of the `main` branch. Edit `index.html` and `en.html` and push to `main` to update the published page.
