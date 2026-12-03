# The garden sensor that "froze" every night: a timed job, not the weather
*An invented, toy example that only shows the format. No real system, place or person is behind it.*

| | |
|---|---|
| When | 2026-03 |
| Domain | home lab · scheduled jobs |
| My role | hobbyist; I built the sensor and its little dashboard |
| Severity | none: a false alarm on a hobby project |
| Skills shown | debugging with data · ruling out the obvious suspect |
| Patterns | `patterns/time-shaped-bugs-start-with-the-calendar.md` |

## 1. Context
A single-board computer in a garden shed reads a temperature sensor every minute and draws a chart.

## 2. Trigger
Every night the chart showed a drop to −40 °C at about 03:00, then normal readings again.

## 3. First read
I believed the sensor was faulty in the cold. Second guess: a loose wire.

## 4. Diagnosis log
| # | Question | What I did | What came back | Ruled in / out |
|---|---|---|---|---|
| 1 | Is the sensor faulty? | Swapped in a second sensor | Same drop, same time | Out: the sensor |
| 2 | Is it the wiring? | Logged raw readings for one night | Raw values were normal; the drop was only in the chart | Out: wiring. In: software |
| 3 | What runs near 03:00? | Listed the scheduled jobs | A nightly log-rotate job restarted the logger | **Root cause** |
| 4 | Why −40? | Read the logger's start-up code | Before the first reading it writes the sensor's "no value" code, which the chart plotted | Confirmed |

## 5. Root cause
A nightly restart made the logger write its "no value" placeholder, and the chart drew it as a real temperature.

## 6. Why it happened
Proven: the chart did not skip placeholder values. Proven: the restart was added without checking what the logger
writes on start-up.

## 7. Options and decision
| Option | Upside | Downside | Reversible? |
|---|---|---|---|
| Skip placeholder values in the chart | small, fixes every restart | none | yes |
| Stop the nightly restart | fewer gaps | logs grow | yes |

Chose: skip placeholders in the chart.

## 8. Actions
- Fix: the chart ignores the placeholder. · Prevent: a note next to the scheduled jobs.
- Verification: a week of nights with no drop.

## 9. What I got wrong
I swapped hardware first. The clock-like regularity (same time every night) pointed at a timed job from day one.

## 10. Lessons
- A problem with a time-of-day shape ⇒ list the scheduled jobs first.

## 11. The 60-second version (STAR)
- **Situation:** a garden sensor showed −40 °C every night at 03:00.
- **Task:** find out why.
- **Action:** ruled out the sensor and wiring with a swap and raw logs, then traced the time to a nightly restart.
- **Result:** one small chart fix; no false drops since.

## 12. Interview angles
"Tell me about a time the obvious suspect was innocent."
