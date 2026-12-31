# Data model

Everything is stored on the phone first. Syncing is opt-in.

## Flight

| Field | Notes |
|---|---|
| id | Local id |
| flight_number | As entered, e.g. "WN 1234" |
| origin, destination | Airport codes |
| scheduled_departure, actual_departure | ISO 8601 with offset |
| scheduled_arrival, actual_arrival | ISO 8601 with offset |
| distance_miles, duration_minutes | For the totals on the dashboard |
| landed_safely | Always true once the flight is logged as finished |
| notes | Free text |

## Check-in (feeling rating)

| Field | Notes |
|---|---|
| flight_id | |
| time | ISO 8601 with offset |
| phase | before, climb, cruise, bumps, descent, after |
| rating | 0 to 10 |
| prompted | true if the app asked, false if the person tapped on their own |

## Bump event

| Field | Notes |
|---|---|
| flight_id | |
| time | |
| lat, lon | If position is known (GPS or schedule estimate) |
| source | button or forecast |

## Heart rate sample (optional)

| Field | Notes |
|---|---|
| flight_id | |
| time | |
| bpm | Only with permission from the watch or health app |

## Photo

| Field | Notes |
|---|---|
| flight_id | Filled in automatically from the flight the photo was taken on or added to |
| taken_at | From the photo, or the time it was added |
| local_uri | Path on the phone; photos are not uploaded |
| caption | Optional |
| use_in_recall | true if the person is happy for it to show on the last-time card |

## Note to future self

| Field | Notes |
|---|---|
| flight_id | The flight it was recorded after |
| recorded_at | |
| kind | voice or text |
| local_uri or text | Voice notes stay on the phone |
| played_at | Set when it plays at the next boarding |

## Derived

- **Anxiety curve:** check-ins in time order for one flight.
- **Before vs. after:** the before rating compared with the average in-air rating.
- **Totals:** flights, miles, hours, bumpy flights survived (flights with at least one bump event).
- **Streak:** safe landings in a row.
- **Last-time card:** the most recent finished flight, its curve, peak and landing ratings, and one photo marked for recall.
- **Bump replay:** the most recent flight with bump events whose in-air ratings stayed low.

See [sample-data/first-flight.json](sample-data/first-flight.json) for an illustrative sample with made-up numbers.
