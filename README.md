# Tech Avishkaar 3.0 Website

A responsive static website for Tech Avishkaar 3.0.

## Included
- Updated event title and dates: December 17–18, 2026
- Registration deadline: December 14, 2026
- About section and live countdown
- Two-day event schedule
- Domains section
- Register Now placeholder (form not connected yet)
- Coordinator phone links and contact email
- Mobile-responsive navigation

## Important configuration
The countdown currently targets **00:00 IST on December 17, 2026** as a date-level placeholder because the official start time has not yet been provided. In `index.html`, edit:
`const EVENT_START_ISO = "2026-12-17T00:00:00+05:30";`
Replace it with the confirmed time, for example:
`const EVENT_START_ISO = "2026-12-17T09:00:00+05:30";`

## Deploy with Vercel
1. Upload the contents of this folder to the root of your GitHub repository.
2. In Vercel, import `thanu-shree-r/tech-avishkaar-3.0`.
3. For this static site, leave the framework preset as Other (or use the detected static setting); no build command is needed.
4. Set the output directory to `.` if Vercel asks for one.
5. Deploy.

The Register Now button currently points to an on-page "Registration opening soon" notice. Add the real form URL later by changing its `href` in `index.html`.

Do not add secrets, API keys, `.env` files, or `node_modules` to this repository.
