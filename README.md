# Royal Nikah — recording edition

Original React 18 / Vite recreation based on the supplied screen recording. Blush rose is default; emerald is selectable in the footer. No source code from the referenced website is included.

## Start

```sh
npm install
npm run dev
```

Build using `npm run build`; deploy `dist/` to a static web host. The supplied standalone HTML preview uses a locally available older React runtime and is intended for browser preview only. It was tested in mobile-sized Chromium for opening, replay, date reveal, language switching, edit and countdown. Vite production build and Safari were not tested.

## Customize

Edit `src/config.js` before building. Specify local date/time (for example `2027-06-30T10:00`), actual venue, parental names, WhatsApp number (country code plus digits without +), dress, transport and accommodation. Photos are optional: add your own images to `public/media` and set `photos: ['./media/photo1.jpg', './media/photo2.jpg']`. Until then the gallery shows decorative placeholders. Edit details in the browser saves locally to that browser only, not to other guests' devices. Pre-wedding events are currently unconfigured. The reference's sample dates and names were not copied.

`public/media/reference-audio.m4a` is the audio track extracted from the user-provided screen recording, not the original isolated master soundtrack. It may contain recording artifacts. For public distribution, replace it with a track you own or have permission to use (or set `music: ''` and remove the file). Audio begins on user interaction. Fonts load from Google Fonts when available; local fallback fonts are used otherwise. The original entrance and dusk garden video assets were not provided separately; the animation and SVG garden are original approximations. The RSVP opens WhatsApp for the guest to send manually; there is no server or database. Calendar links and venue map require real details and internet connectivity. The page must be hosted for public sharing.

## Entrance v3
Rose entrance uses original embossed botanical artwork, a dimensional flap, metallic wax seal and decorative filigree, embedded in src/style.css. Existing React controls and invitation sections are retained. No screenshot is used as a clickable image. The reference audio is retained from the prior project; obtain permission before publishing.
