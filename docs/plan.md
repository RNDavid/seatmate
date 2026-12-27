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

## v1 and later

**v1:** the companion chat (online, plus a basic offline mode), flight lookup from one data source, the before rating, in-air check-ins and the bump button, offline breathing and grounding, on-phone storage, and a flight log with the map, totals and before vs. after.

**Later:** smartwatch heart rate, bumpy-stretch forecasts if a good source exists, the calm day preview, sharing, and any paid extra.

## Open questions

- **Platform:** Android first, building on the Sproutle experience, or a cross-platform toolkit to reach iPhone fliers too.
- **Flight data (options to check, not yet verified):** OpenSky Network, AviationStack and FlightAware AeroAPI for flights; the NOAA Aviation Weather Center's turbulence products and pilot reports for bumps. Coverage, terms and cost all need checking.
- **Position without Wi-Fi:** whether phone GPS works reliably in airplane mode, or whether to estimate position from the schedule.
- **Companion offline:** an on-device model, scripted calm responses, or a mix.
- **Money:** a free core with an optional paid extra. Calming tools always free. How much companion chat is free, given each online message costs a model call.
- **Name:** whether "Seatmate" is free in the app stores and as a domain.
- **Privacy:** ratings and heart rate are personal. Keep them on the phone by default, make syncing opt-in, and make deleting easy.
- **Framing:** a comfort tool, not a medical one. No diagnosis or treatment claims, and a gentle pointer to professional help for people who need more.
