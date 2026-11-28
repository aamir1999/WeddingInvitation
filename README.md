# Royal Flora — Muslim wedding invitation

React 18 + Vite. Run `npm install` and `npm run dev`. For deployment, `npm run build` and publish `dist/` (Vercel/Netlify: Vite preset, build `npm run build`, output `dist`).

Original layered botanical artwork, ivory doors, 4.05-second opening, animated petals, arched hero, repeating side florals, English/Urdu/Arabic, scratch date, countdown, calendar, timeline, RSVP, and editable demo details. The WebP images are generated from the editable SVG artwork in `public/media`. CSS embeds optimized artwork to allow offline preview. `src/App.jsx` holds components and translations; `src/config.js` holds sample names, primary dates, location, music, photo URLs and WhatsApp number. The two pre-wedding events and arrival are in the timeline JSX. Names remain Test & Test from the earlier request. No real event or accommodation booking is implied.

## Reference demo schedule (London, GMT)
- Monday, February 28, 2028, 8:30 PM: Mehendi, bride's house.
- Tuesday, February 29, 2028, 10:00 AM: guest arrival; 10:30 AM: Nikah (reference: wedding ceremony); 8:00 PM: Haldi, groom's house.
- Thursday, March 2, 2028, 7:30 PM: Walima (reference: reception).
- Reference venue: Grand Palace Hall, city centre, London. Transportation pickup Central Station 3:30 PM; reference accommodation code WEDDING2028. Verify actual venue and arrangements before publication.

The preview audio is extracted from the supplied screen recording, not a licensed master track. Replace it with music you have rights to publish. For example, set `music: './media/your-track.mp3'` in config. Gallery contains original decorative placeholders, not the reference photos. RSVP only sends through WhatsApp after you configure an international phone number without +. Map uses a location search, not verified coordinates. Date settings use GMT (appropriate for the demo's February/March dates); if using dates during daylight-saving months, update timezone handling. Changes in the edit form are saved in the current browser only; update config for shared deployments.

The standalone preview is packaged separately using the locally available React 16 runtime, and tested in mobile-sized Chromium. React 18 Vite production build and physical iPhone Safari were not tested. The direct static HTML is a no-JS alternative, with no audio/animation/RSVP. The design is an original approximation of the reference, not a pixel-identical clone or original cinematic video.

## Scratch-only update
The heart has no reveal button. Drag a finger or mouse across the coating; once 55% of the actual heart area has been erased, the remaining coating clears. The countdown remains live and targets 29 February 2028, 10:30 AM London/GMT by default. The no-JavaScript fallback cannot support scratching or a live countdown.
