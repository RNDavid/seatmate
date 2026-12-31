# Seatmate plan

## Why this exists

Talking to an LLM during a flight can be oddly reassuring. Knowing there's an outlet to talk to, at any moment, is a big part of that.

For many nervous fliers the fear is mostly anticipatory: it peaks before the flight, often hours ahead, and fades once the plane is in the air. On the ground afterwards it feels fine, so memory smooths the real experience over. Seatmate should catch the dread early, keep people steady in the air, and show them honest proof that flights go better than they fear.

**Who it's for:** people who are nervous about flying but fly anyway.

**Goal:** help nervous fliers first. Earning money is secondary, though worth trying.

## Core loop

### Before the flight

- Enter a flight number and get the route, weather and expected bumpy stretches in plain, calm words.
- A calm preview of the day (what happens when) to take the edge off early-morning dread.
- A quick "how are you feeling" rating, 1 to 10.
- **Last-time card at boarding:** a quick look back at your most recent flight, with its anxiety curve and a photo if you took one, for example a rainy runway with "You landed in this and rated it a 2." (See *Remembering past flights* below.)

### In the air

- **The companion, at the heart of the app:** someone to talk to at any moment. LLM chat when plane Wi-Fi works, and a simpler offline mode when it doesn't. This is a core feature, not an add-on.
- **A pilot's voice when the bumps start:** short, calm lines like a co-pilot announcement, for example "This is light chop, it's common on this route, and it usually lasts about 10 minutes." It only says what the flight data supports.
- **A calm home screen:** where you are, time left, what comes next.
- **An offline panic button** with guided breathing and grounding. Plane Wi-Fi is unreliable, so every calming feature works offline.
- **Honest in-air capture, the "true north" measure:** one-tap 1 to 10 check-ins at set moments (after climb, mid-cruise, during bumps, descent), a bump button that logs time and position, and optional smartwatch heart rate with permission. Everything saves offline and syncs later.

### After landing

- **Confidence dashboard:** a route map that fills in with every flight, with totals for flights, miles, hours and "all landed safely."
- **Before vs. after:** shows the dread is usually worse than the flight ("you expected 7, the flight was 4").
- **An anxiety curve for each flight**, and a count of bumpy flights survived.
- **Photo gallery per flight:** photos attach to the flight they came from, with the date and route filled in. They stay on the phone, so nothing has to upload.
- **A note to your future self:** a short voice or text note recorded after landing, played back at the next boarding.

### Remembering past flights

Memory smooths flights over, and the dread before the next one tends to forget how the last one went. Seatmate brings recent flights back at the moments that matter, so the proof that flights go fine is right in front of you.

- **Last-time card:** before boarding, the most recent flight's curve, rating and photo.
- **Note to your future self:** your own words from the last landing, played at the next boarding.
- **Bump replay:** when bumps start, a reminder of the last bumpy stretch you rated low ("Your last flight had 20 minutes of chop over the mountains, and you rated it a 3").
- **Streak count:** safe landings in a row on the home screen, a quick version of the confidence dashboard.

All examples here are made up. Every recall feature only uses the person's own logged flights.

## v1 and later

**v1:** the companion chat (online, plus a basic offline mode), flight lookup from one data source, the before rating, in-air check-ins and the bump button, offline breathing and grounding, on-phone storage, a flight log with the map, totals and before vs. after, the last-time card and the streak count (both built from data v1 already logs).

**Next:** the photo gallery, the note to your future self, and bump replay.

**Later:** smartwatch heart rate, bumpy-stretch forecasts if a good source exists, the calm day preview, sharing, and any paid extra.

## Open questions

- **Platform:** Android first, building on the Sproutle experience, or a cross-platform toolkit to reach iPhone fliers too.
- **Flight data (options to check, not yet verified):** OpenSky Network, AviationStack and FlightAware AeroAPI for flights; the NOAA Aviation Weather Center's turbulence products and pilot reports for bumps. Coverage, terms and cost all need checking.
- **Position without Wi-Fi:** whether phone GPS works reliably in airplane mode, or whether to estimate position from the schedule.
- **Companion offline:** an on-device model, scripted calm responses, or a mix.
- **Money:** a free core with an optional paid extra. Calming tools always free. How much companion chat is free, given each online message costs a model call.
- **Name:** whether "Seatmate" is free in the app stores and as a domain.
- **Privacy:** ratings, heart rate, photos and notes are personal. Keep them on the phone by default, make syncing opt-in, and make deleting easy.
- **Framing:** a comfort tool, not a medical one. No diagnosis or treatment claims, and a gentle pointer to professional help for people who need more.
