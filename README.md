# Pushpanjali School — demo

Next.js 15, React 19, Tailwind CSS 3. Single-page responsive school presentation.

## Run locally
Install Node.js 20 or newer, then in this folder:
```
npm install
npm run dev
```
Open http://localhost:3000. For production: `npm run build` then `npm start`.

## Deploy
Push this folder's contents to a GitHub repository and import it into Vercel. Select Next.js and deploy. Alternatively use any Node.js host. This is not a static HTML file.

## Edit
All notices, gallery, facilities, academic descriptions and school contact settings are in `data/school.js`. Set `school.phone` and `school.whatsapp` (international digits, e.g. 91 followed by the number) only after obtaining permission. The default contact button goes to the contact section, and the WhatsApp placeholder does not open WhatsApp until configured. The top call/contact button currently goes to contact; to enable direct calls, change it to a tel: link using the verified number. Forms are front-end demonstrations only: no data is sent or stored. Connect a secure backend and privacy policy before collecting real enquiries. The map uses a Google Maps search embed. Photos are remote Unsplash placeholders, not school photographs; verify availability and usage rights before launch. Replace with approved school imagery as appropriate. Notices download as text files. All notices, testimonials, principal message and facilities are illustrative and should be verified before publication.
