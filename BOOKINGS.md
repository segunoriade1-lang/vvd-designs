# Blocking booked dates

The quote shop reads `bookings.json`. Every approved rental you add there reduces what customers
can request for dates that overlap it. When nothing is left, the site tells them the date is booked.

## Add a booking (from your phone or computer)

1. Open https://github.com/segunoriade1-lang/vvd-designs/blob/main/bookings.json
2. Click the pencil icon (Edit).
3. Add one line per approved rental, then click **Commit changes**. The site updates in about a minute.

```json
[
  { "from": "2027-06-11", "to": "2027-06-13", "statement": 2, "centrepiece": 8 },
  { "from": "2027-07-02", "to": "2027-07-04", "statement": 6, "centrepiece": 0 }
]
```

- `from`: pickup day. `to`: return day. Use YYYY-MM-DD.
- `statement`: how many statement arrangements are out. `centrepiece`: how many centrepieces are out.
- Separate lines with a comma; no comma after the last one.
- Don't put client names here. This file is public.

A customer's request covers the day before their event (pickup), the event day and the day after (return),
so any booking that overlaps those days counts against your 6 statement pieces and 12 centrepieces.

You can delete past bookings any time; they no longer affect future dates.
