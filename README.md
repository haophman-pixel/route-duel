# Route Duel

Think you know London? Two stations, one clock: plan the quickest valid route on the Tube, Elizabeth line, Overground and DLR.

- **Solo, 2 player or online**, each as **Classic** (one journey at a time) or **Rush hour** (60 seconds, as many journeys as you can).
- **Find players** matches you with whoever else is looking right now. Private games take up to 8 friends with a code or an invite link.

The whole game is `index.html`. Online play runs on [Supabase Realtime](https://supabase.com/docs/guides/realtime) presence: nothing is stored about players, and the only table is a one-row `heartbeat` that keeps the free project awake (see `.github/workflows/keep-awake.yml`).

## Settings

`config.js` holds the Supabase project URL and its **publishable** key. Both are public by design. Never put the secret or `service_role` key in this repository.

## Credits

- Network data by Oliver O'Brien, derived from OpenStreetMap ([CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/)), so this game stays free and non-commercial.
- Station entry and exit counts from TfL, September 2024 to September 2025. Powered by TfL Open Data.
- Unofficial fan-made game. Not affiliated with or endorsed by Transport for London.
