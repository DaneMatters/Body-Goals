# Body Goals PWA Remake

A standalone installable PWA rebuilt around the requested workout flow.

## Stays where you left it
The app remembers which tab you're on (Home/Workouts/Food/Progress/More)
and restores it on the next load — a refresh, a service worker update, or
reopening the installed app won't dump you back on Home. If you refresh
mid-workout, it also drops you straight back into that in-progress
session instead of the tab you'd otherwise land on.

## Popups close on a tap outside them
Every popup in the app — a workout summary, a day's history, a trophy's
detail, program pickers, all of it — closes if you tap anywhere outside
its card, not just its Close button. Tapping inside the card itself never
closes it, so scrolling or tapping a button inside is safe.

## Home: current PRs and trophies
Home used to be a live Now/Next schedule queue (a wake-up-anchored daily
to-do list with its own EDIT SCHEDULE mode). That's gone — in practice,
water and food get logged from the Food tab and workouts from the
Workouts tab, so the schedule queue was one more click without a real
use. Home is now a quick trophy case instead: a CURRENT PRs card shows
your best-ever estimated 1RM on each of four lifts (Bench, Barbell Back
Squat, Barbell Deadlift, Standing Barbell Military Press/Overhead Press)
with the date it was set, and a TROPHIES card shows your most recently
earned trophies
in full color (up to 6), with an "N of 28" pill that jumps straight to
Progress → Trophies for the complete list. Log nothing yet and TROPHIES
shows a plain empty-state message instead of a blank card. The
CALORIES/PROTEIN/WATER snapshot for today still sits at the bottom,
unchanged (carbs and fat are tracked too now, but only shown in full on
the Food tab itself — Home stays a quick glance, not a macro dashboard).

The level/XP bar that used to sit at the top of Home is gone from
there — it's still visible on Progress → Trophies, just not duplicated
on Home anymore. In its old spot sits a CONSISTENCY card (the same
contribution-grid heatmap described below), so the first thing Home
shows is actual logged activity instead of an XP number.

(The TODAY'S QUEST card that used to sit here — a rotating daily nudge
to log a weigh-in, a workout, water, or protein — has been removed.)

"Bench" isn't tied to one specific bench variant: it shows whichever of
Incline Barbell Bench Press or Flat Barbell Bench Press currently has
the higher estimated 1RM, so the tile always reflects your actual best
bench rather than going stale the moment your program (or your own
focus) shifts from one variant to the other. The badges that reference
"a main lift" (Two/Three/Four Plates, Hat Trick) count a PR on either
bench variant the same way.

Tap any CURRENT PR tile and a pop-up shows exactly which set produced
that estimate (weight × reps, and the date), the Epley formula math that
turned it into a 1RM number (e.g. "100 × (1 + 12 ÷ 30) = 140 lb"), and a
VIEW FULL WORKOUT button when it came from a workout still in the app —
no more digging through History to find where a number came from. A PR
sourced from the bundled historical data (no live workout behind it)
just skips that button.

A tile also shows a green "▲ +N lb this month" line when that lift's
all-time best grew in the last 30 days — comparing today's best against
whatever the best already was 30+ days ago. No PR in the last month
(or no data from before then to compare against) just omits the line
rather than showing a flat "+0".

## Exercise Progress (1RM tab)
Progress has its own **1RM** tab — pick any exercise you've ever logged
(from either the app or the bundled historical data) and see its
estimated 1RM (Epley formula) plotted over time, for literally any
movement, not just the program's main lifts (e.g. Barbell Curl works
fine). A lift is one entry in the picker even when the bundled data and
the program call it different things: every exercise's `history` aliases
are folded into one canonical name, so "Barbell Squat" and "Barbell Back
Squat" are a single continuous line rather than two half-histories.

Two stats sit above the chart, because they answer different questions:
**est. 1RM** is your best estimate from the last eight weeks, so one
light or deload session no longer reads as losing strength, and
**all-time best** is your highest estimate ever, with the date it
happened. Right below those, the same green "▲ +N lb this month" trend
line as the Home page's main-lift tiles now shows up here too, for
whichever exercise is selected — comparing today's best estimate against
whatever the best already was 30+ days ago, omitted when there's nothing
to compare against yet.

Tap either the est. 1RM or all-time best tile and the same detail pop-up
used for the Home page's PR tiles opens: the exact set behind that
number (weight × reps, and the date), the Epley formula math that turned
it into a 1RM estimate, and a VIEW FULL WORKOUT button when it came from
a workout still in the app. Keeps the card itself uncluttered while
still answering "how was this actually calculated, and from which
session" on demand.

Same 1m/3m/6m/1y/all range toggles as the other charts, and the y-axis
zooms to the data instead of always starting at zero, so a trend is
actually visible rather than squashed into the top third. The picker
itself is sorted by how much you actually use each lift — most logged
sessions first, ties broken by total volume — instead of alphabetically,
so the exercises you actually check sit at the top instead of requiring
a scroll through 60+ options to find. Drag a finger anywhere across the
chart to scrub it: a crosshair follows your finger, the nearest session
highlights, and its date and weight read out above. Vertical scrolling
still works normally while you do it. If your logged sets outrun the
1RM your program is using for that lift, the card says so and offers a
one-tap update, since a stale 1RM means every %1RM-prescribed weight is
running light.

## Training charts and history
Cards originally on Progress → Charts/History, inspired by FitNotes'
analysis view but scoped down to what's actually useful day to day.
**Training Volume and History are currently hidden from the Progress
tab bar** (Overview, 1RM, and Trophies are the reachable tabs now) —
the code and descriptions below are unchanged and accurate, there's
just no tab to reach them from at the moment. Exercise Progress is the
exception: it has its own **1RM** tab, described separately below.
- **Training Volume** — a line chart of total lb×reps volume per day,
  combining your own logged workouts with the bundled historical data, with
  1m/3m/6m/1y/all range toggles.
- **LOG WEIGHT** (Progress → Overview, top card) — the scale dropdown
  defaults to whichever scale you'd actually be using that day: Gym
  scale is pre-selected Monday–Friday, Home scale Saturday–Sunday
  (based on the device's local date), so the common case needs no
  extra tap. Both options stay in the dropdown either way — it's just
  which one comes pre-selected.
- **Bodyweight Trend** (Progress → Overview, right below LATEST) — every
  logged weigh-in plotted as a line, same 1m/3m/6m/1y/all toggles and
  scrub-to-read interaction as the other two charts, y-axis zoomed to the
  data so a few pounds of real movement is actually visible instead of
  flattened against a 0–lb axis. Reads straight from the same entries
  RECENT WEIGHTS lists below it — delete one there and the chart updates
  too.
- **Consistency** (moved to Home, in the level bar's old spot — not
  affected by Charts being hidden) — a GitHub-style contribution grid,
  18 weeks of workout days as a 7-row grid, darker-to-brighter green by how
  much volume that day moved relative to the rest of the visible window
  (not your all-time max, so a recent light stretch doesn't read as empty
  just because some session months ago was huge). An Insanity-only day with
  no lifted weight still shows as the lightest shade — logged counts as
  logged. Hover/tap a cell for the exact date and volume.
- **History** — pick any date and see everything logged that day in one
  place: workouts, Insanity, bundled historical exercises, food, water, and
  bodyweight. This is how you look back at a specific past day (e.g. a
  session logged from old FitNotes data) without it being buried in a filter.
  Food, water, and bodyweight entries there all have a delete button too
  — the fix for an accidental duplicate or a fat-fingered number. Every
  delete (there, Today's Entries, and everywhere else a ✕ shows up) asks
  for a confirmation first, since a bare ✕ next to real data is too easy
  to tap by accident. Deleting a bodyweight entry also drops any
  bodyweight-milestone trophy (5 lb gain, 10 lb gain, 200 lb, 220 lb) it
  earned if the remaining entries no longer qualify — no permanent trophy
  for a typo.

## Patterns
Also currently hidden from the Progress tab bar, same as Training
Volume/History above — code and description unchanged, just not
reachable from a tab right now. A card breaks your
logged water and calories into six
time-of-day buckets (Early AM through Night), averaged across every day
you've logged anything, with a bar per bucket so a dip — say, an afternoon
you consistently undereat or underdrink — is visible at a glance instead of
buried in daily totals. Shows "Based on N days logged" so the sample size
is always honest; needs no setup beyond logging food and water normally.

## Favorite meals
For meals you eat close to the same way every time, the Food tab has a
"Favorites" grid grouped by Breakfast/Lunch/Dinner/Snack/Shake. A favorite
isn't a single calorie/protein number anymore — it's a list of ingredients
(e.g. "Usual Don Pablo's Breakfast" = 6× Egg, 3× French Toast, Hash
Browns, 3× Bacon), each with its own calories/protein/carbs/fat, so the
favorite's totals are always the sum of its real contents instead of a
number you have to remember or re-derive later.

Tapping a favorite opens a quick review instead of logging instantly: it
shows every ingredient with a +/- stepper so you can bump anything up or
down just for today (skipped an egg? tap −1) without changing the saved
favorite — LOG IT logs that adjusted total, and the favorite goes right
back to its normal recipe next time. Tapping the quantity number itself
(instead of +/-) opens a prompt for typing an exact amount, for anything
+/- 1 can't reach — a scoop and a half of protein, 0.3 of something.
EDIT FAVORITES still adds (name it, pick an icon) or deletes one, and
now also has a pencil (✎) to edit an existing favorite's ingredient
list permanently — add, remove, or adjust quantities, which is how
you'd update a favorite's actual usual recipe (as opposed to a one-off
tweak for today).

Ingredients come from a shared library: the first time you use one (e.g.
Egg) you set its macros once, and every favorite after that just picks
it from a list instead of retyping numbers. New ingredients can also take
a unit (oz, cup, scoop, tbsp — whatever fits), so quantities are the
actual amount you used rather than a multiplier you'd have to do the
math for — "how many oz of milk did you use" instead of "what's 14 ÷ 10."
A unit is optional; leave it blank and the ingredient is just a generic
per-serving amount, same as before. + New Ingredient while
building a favorite adds it to that shared list automatically.

Favorites created before this existed still work exactly as before —
they show up with their old saved total, and the first time you edit one
it becomes a single ingredient line you can then split up into real
contents whenever you want. Manual entry below the grid still works for
anything that isn't a go-to, now with Carbs/Fat fields alongside
Calories/Protein.

## Tap a metric to see what's behind it
TODAY, PROTEIN, CARBS, FAT and WATER on the Food tab aren't just
numbers — tap any of them and a popup lists today's entries sorted
most-to-least by that specific metric (so tapping FAT shows your
fattiest food first, tapping CARBS re-sorts the same entries by carbs
instead), each with its full cal/protein/carb/fat breakdown for
context. Tapping WATER lists today's water entries by amount instead.
It's a different view of the same day, not new data — nothing here
needs setup beyond logging normally.

## Daily targets and "what should I eat?"
A card below LOG CONSUMED FOOD tracks daily calorie/protein/carb/fat
targets against what's actually logged so far — SET DAILY TARGETS asks
for the four numbers once, and from then on the card shows REMAINING
TODAY instead of asking again (✎ to change them later). Nothing here
is calculated for you — targets are whatever you set, same as every
other number in this app.

💡 WHAT SHOULD I EAT? identifies whichever target you're furthest
behind on (as a percentage of that target, not raw grams, so being
50g short on a 100g target outranks being 80g short on a 500g one)
and uses that to filter candidates — but ranks them by how well each
favorite's *full* set of totals (calories, protein, carbs, and fat
together, protein weighted higher, overshoot tolerated more than
falling short) fits everything you still have left today, not just
the one macro named in the headline. That's the same scoring
PLAN LUNCH + DINNER uses for its pairings, applied to single
favorites here, so a favorite that happens to match the named macro
closely but would blow way past your remaining calories doesn't
jump to the top just for that. Not a generic "eat more protein" tip,
your actual go-to meals, pulled from whatever you've already built in
the favorites/ingredients system above. Tapping LOG on a suggestion
opens the same quantity-adjust review screen as tapping the favorite
directly, so you can still tweak the serving before it's logged.

📅 PLAN LUNCH + DINNER goes a step further: instead of one suggestion
at a time, it pairs up two of your favorites — one from your Lunch
favorites, one from your Dinner favorites (falling back to any
non-breakfast favorite, then any favorite, if you don't have enough in
a category) — and picks whichever pairing's combined totals land
closest to everything you still need today (calories, protein, carbs,
fat all at once, with protein weighted higher and small overshoots
tolerated more than falling short, since the targets in this app are
usually set up for a lean bulk). It shows the Lunch pick, the Dinner
pick, their combined totals, and how that combo compares to what's
left today, with up to 5 ranked pairings to flip through via TRY
ANOTHER COMBO if the top one isn't what you're in the mood for.
Tapping LOG on either pick opens the same quantity-adjust review
screen as everywhere else.

## Barcode scanning
A "📷 SCAN BARCODE" button sits right above the manual Food / meal
entry fields. It opens the phone's camera, reads a standard barcode
(EAN-13/8, UPC-A/E — what's on virtually all packaged food) using the
browser's built-in barcode detector, no library or server needed, then
looks the product up against [Open Food Facts](https://world.openfoodfacts.org/),
a free, keyless, community-run food database. A match fills in the
name, calories, protein, carbs and fat — from the product's own label
serving size when it has one, per 100 g otherwise (worth a glance
before logging, since that's not your actual portion) — into the
manual-entry fields so you can check and adjust before tapping LOG
CONSUMED FOOD, same as typing it in by hand. Nothing auto-logs.

A camera read a real barcode printed on a curved, glossy bottle cap —
a genuinely hard case for any scanner — so there's always a manual
fallback: a "Barcode number" field sits right below the camera view
(or in place of it, if the browser lacks camera-barcode support at
all), and typing the digits by hand runs the exact same Open Food
Facts lookup. Camera failing is never a dead end — it's always "type
it instead," not "type all four macros yourself."

Open Food Facts also sometimes finds the product but has no nutrition
numbers on file for it at all (small/low-volume items like gum and
mints are the usual case) — the app checks for that specifically and
leaves the calorie/protein/carb/fat fields blank with a clear "found
it, but no data" message, rather than silently filling in 0s that look
like a real (and wrong) answer.

## Nutrition label scanning
Barcode scanning only works when there's a barcode to read and Open
Food Facts actually has that exact product on file — plenty of things
(fresh food, restaurant items, anything without a UPC) have neither. A
"🏷️ SCAN NUTRITION LABEL" button sits right under SCAN BARCODE for
those cases: it opens the camera, you point it at a Nutrition Facts
panel and tap CAPTURE, and on-device text recognition
([Tesseract.js](https://github.com/naptha/tesseract.js), loaded from a
CDN the first time you use this feature) reads the printed numbers
directly off the label — no AI image-recognition API, no server, no
API key, nothing sent anywhere. It's genuinely reading text, not
identifying what the product is, so it works equally well on a cereal
box, a restaurant's printed nutrition card, or a supplement tub.

It looks for "Calories", "Protein", "Total Fat" (specifically the
total line, not Saturated/Trans Fat), and "Total Carbohydrate" and
fills in whatever it can read into the same manual-entry fields the
other two input methods use. A field it couldn't confidently read is
left blank rather than guessed — same philosophy as the barcode
scanner's "no data on file" case — and the confirmation message names
exactly which field(s) still need a manual look. A photo with no
readable nutrition numbers at all (blurry, wrong angle, not a label)
leaves every field untouched instead of filling in zeros.

The OCR engine itself (~a few MB) downloads from a CDN the first time
you use this feature in a session, so it needs a network connection
on first use; the browser caches it afterward. Reading always happens
on your phone — the photo itself is never uploaded anywhere.

One honest limit: it only works for barcoded packaged goods (protein
bars, drinks, cereal — not Don Pablo's or anything homemade).

## Water logging
Real amounts, not just a checkbox. The Food tab logs water the same way
food favorites work: a blue "💧 Water Bottle" button sits right above
your food favorites (always 500 mL, one tap, no separate card or
custom-amount form to deal with), with a running total against the
3.5 L daily baseline shown as its own WATER tile next to TODAY, PROTEIN,
CARBS and FAT, and as a metric tile on Home. Logged water shows up alongside
food in Today's Entries — sorted together by time — and every entry,
water or food, has a delete (✕) button there and in History if one gets
logged by mistake (e.g. a duplicate).

Right next to it sits an amber "🧡 Gatorade (24 oz)" button, same
one-tap pattern — logs 160 cal / 0g protein / 43g carb / 0g fat, taken
straight off the actual bottle label (a 24 oz bottle is 2 servings).
It's a plain food-log entry, not a special case, so it counts toward
CARBS/FAT same as anything else.

## Icon accents across the app
Every stat tile app-wide carries a small icon next to its label now,
matching the 💧 on the Water Bottle button: 🔥 Calories, 💪 Protein, 💧
Water (Home and Food), 🏋️ Est. 1RM / 🏆 All-Time Best (Progress →
1RM), and 📊 Volume / ✅ Sets (tapping into a
logged workout from Workout History). Purely cosmetic — no data or
behavior changes, just a consistent visual language across tiles that
already existed.

The same pass extends to the primary quick-action buttons: 🏋️ on every
start/resume-workout button (the Workouts tab's day-preview EXERCISES
card), 📋 on VIEW TODAY'S WORKOUT, ✅ on the Insanity catch-up modal's
LOG N DAY(S) confirm button, ⚡ on both LOG INSANITY buttons, 🔁 on
CATCH UP, 🍽️ on LOG CONSUMED FOOD, and ⚖️ on LOG WEIGHT. Same buttons,
same actions — just faster to spot at a glance.

## Workouts tab: one place to start today's workout
The Workouts tab used to open with a TODAY'S TRAINING card duplicating
what the EXERCISES card right below it already showed, sometimes with
two different-looking action buttons on screen at once. That card is
gone — THIS WEEK now leads the page, followed by tonight's Insanity
line (still its own LOG button and missed-day CATCH UP nudge) if
Insanity is enabled for the active program, then the day-preview
EXERCISES card. That card's action button now tracks today's real
status: 🏋️ START / LOG THIS WORKOUT normally, 🏋️ RESUME WORKOUT if a
session's in progress, and 📋 VIEW TODAY'S WORKOUT once today's session
is actually logged — but only while today itself is the day selected
in THIS WEEK. Preview a different day (say, catching up on Friday)
and it stays 🏋️ START / LOG THIS WORKOUT for that day, regardless of
whether today's own workout is already done.

## Workout history calendar
WORKOUT HISTORY at the bottom of the Workouts tab leads with ALL
WORKOUTS — a real month calendar instead of a flat scrolling list. Any
day with a logged workout shows a translucent green checkmark behind the
date number, and any day a trophy was earned shows a small trophy icon in
its corner — tap that day and everything logged shows up in a pop-up:
the workout(s) themselves, plus food, water, and bodyweight if any were
logged that day, and any trophy earned that day up top with its name. ‹
and › step between months. It's the same day-detail view Progress →
History uses (currently hidden from that tab bar, but this calendar
popup reaches the same underlying view directly either way).

The other tabs switch away from the calendar to a plain chronological
list of just that tab's workouts (name, date, work sets, volume), the
same list style Workout History used before the calendar existed — tap
one to open its full detail, same as before. Only All Workouts is a
calendar; a calendar filtered down to one tab would mostly be empty
squares, so a list reads better there.

These tabs are the program's own day names, not fixed bodypart
categories — whatever your active program's days are actually called
(Upper A/Lower A/Upper B/Lower B for the Upper/Lower split, Chest/
Legs/Shoulders/Arms/Back for the bro-split default, or anything a
custom program's days are named) shows up as a tab, built from the
exact name each workout was logged under. A bro-split day trains one
muscle group, so filtering by Chest or Legs still works the way it
always did; a program like Upper/Lower where one session trains
several muscle groups at once wouldn't fit neatly into any single
bodypart tab anyway, and now doesn't try to — Upper A is just its own
tab. Switching programs doesn't drop old tabs either: any day name
you've ever actually logged a workout under keeps its own tab
(ordered after the current program's own days), so past history under
an old program's day names stays just as filterable as it was before
you switched. (The day-chip icons above and the Chest Champion/Back
Builder/etc. trophies still use exercise-name matching to detect
bodypart work across any program — that part is unchanged, since
"did this session include leg work" is still a meaningful question
regardless of what the session as a whole was called.)

Every workout has always recorded exactly when it happened — the app
just wasn't showing it anywhere. It now is: the time (and a start–end
range once you've finished one, if they differ) shows right next to the
date wherever a workout appears — the bodypart lists, a calendar day's
pop-up, and the workout's own detail view — so "what time was I
actually at the gym" is answerable at a glance, today or years from
now. A workout backfilled via + Add Workout shows whatever time you
happened to add it, since there's no way to know the real one after
the fact; everything logged through a normal session carries its real
clock time automatically.

## Food history
The Food tab isn't just today anymore — scroll past Today's Entries and a
FOOD HISTORY card shows the same kind of month calendar as Workout
History. Any day you logged food or water shows a translucent checkmark,
any day a trophy was earned shows a trophy icon, and tapping a day pops up
everything logged that day — food and water entries with their own
delete buttons, same as Today's Entries, plus any workout or bodyweight
entry logged that day too. ‹ and › step between months, independently of
the Workouts tab's own calendar. Today itself stays in its own card
above, so nothing is shown twice.

## 12-week Power Bodybuilding program
The default Mon–Fri split (Chest/Legs/Shoulders/Arms/Back) runs a 12-week
%1RM-based progression on the three main lifts — Incline Barbell Bench
Press, Barbell Back Squat, Barbell Deadlift. Sets stay fixed at 5; only
reps and load intensity change every 4-week phase: Weeks 1–4 are 5×4 @
70% 1RM, Weeks 5–8 are 5×3 @ 80%, Weeks 9–12 are 5×2 @ 90%, based on the
program start date recorded the first time this version loads. Enter each
lift's 1RM from the Workouts tab (the program dropdown's Edit Current
Program option) to see the phase's suggested weight as a banner above
the sets ("70% phase target: 100 lb for 4 reps × 5 sets"); the weight
that actually pre-fills each set, though, is always whatever you lifted
last session, regardless of the suggested target or a rep count that
changed between phases — the %1RM number is a reference to weigh
against, not something that silently overrides what you're actually
capable of lifting that day. Reps still follow the current phase.
Accessory exercises for every day keep fixed
sets/reps and are unaffected by phasing. The three main lifts each
pre-populate 2 warm-up sets (ramping to roughly 50%/70% of that day's
work weight) ahead of the working sets, and rest between their heavy
sets is 3 minutes, matching the source program. Standing Barbell
Military Press on Shoulders day runs 5×4. No cardio progression is bundled
with this program — Insanity is tracked and logged entirely separately.
Starting 1RMs (145/155/190 lb for bench/squat/deadlift) are pre-seeded
from recent bundled FitNotes history rather than a fresh max-effort test —
adjust them via Edit Current Program once real Week 1 sets show whether
they're on.

The progress line above the week strip ("DAY 53 of 60 · 53 workouts
done · 5 days left") counts scheduled workout days (Mon–Fri by
default) across the 12-week/84-day window from the program's start
date — not calendar days. If a scheduled day in the past was never
logged and never made up, it shows up as a third number, "N missed",
so the three figures always add up to the total (53 done + 2 missed +
5 left = 60); the missed count simply doesn't appear at all when
there's nothing to report. Catching up on a missed day by training on
a different, non-scheduled day (any weekend session, for this
program) still resolves it — each such session forgives one missed
day, so the total keeps reconciling instead of ever showing more done
than the program actually calls for.

## 5-Day Powerbuilding
A third bundled program, ported from a 5-day Chest/Legs/Shoulders/Arms/Back
split originally run in another fitness app (FitNotes) — Monday–Friday,
weekends rest. Exercise names and set counts come straight from that
program; rep ranges, starting weights, and rest times for every
exercise come from the bundled historical FitNotes data for that exact
exercise (reusing an existing program's definition outright wherever
the same exercise/rep-scheme already existed there, e.g. the Arms day
is identical to Mike O'Hearn's own). Three lifts — Barbell Squat (7
sets), Standing Military Press (4 sets), Dead Lift (7 sets) — are set
to a flat, low rep count (3, 3, and 2 respectively) matching the exact
historical sessions logged at that same set count, which in practice
were a heavier top set followed by ramping-down backoff sets; this app
only supports one rep target per exercise rather than a different
number per set, so the backoff pattern itself isn't represented —
adjust via Edit Program if you actually ramp weight set to set. The
source template's ab and cardio finishers (Hanging Leg Raise/Hanging
Knee Raise, Face Pulls) are included since they're weight×reps
movements this app already tracks; the cardio finishers (Stationary
Bike, Stair Climber) aren't, since this app only tracks weight×reps,
not time-based cardio — log those separately however you prefer. Like
the Upper/Lower program, it's added to Manage Programs without being
auto-activated — switch to it from the program dropdown whenever
you're ready to run it, and it gets its own bodypart-matched cool-down
stretch videos (reusing the exact same videos as Mike O'Hearn's
matching bodypart days) and day-matched colors, same as every other
bundled program.

## Quick Arm Workout
A 🦾 QUICK ARM WORKOUT button sits right on the Workouts tab, above
Today's Exercises, for whenever a session didn't hit arms enough and
you want to add a dedicated arm finisher without switching programs or
building anything by hand. Tapping it starts a session using the Mike
O'Hearn program's own Arms day — all 6 exercises, seeded from your own
logged history the same way any other session is — and logs it under
the name "Arms" once finished, same as if it were a normal workout
(it'll show up as its own "Arms" tab in Workout History too). It reads
Mike O'Hearn's Arms day whether or not that program is currently
active, and starting it doesn't touch which program is loaded, your
day/week counter, or anything else about your active program —
finishing it (or cancelling it) leaves everything exactly where it was.
Only blocked the same way any other workout start is: if you already
have a workout in progress, the button resumes that one instead of
starting a second.

## Multiple programs
More than one full program can be saved at once, and only one is ever
"loaded" and active — the one the Workouts tab actually shows and starts
sessions from. The active program's name, right inside THIS WEEK's
progress widget (see below), is itself one compact dropdown that
handles all of it: pick a saved program to switch to it, with a
confirmation since it changes what you're training mid-plan; pick
"✎ Edit Current Program" to jump into editing the active program's days
and exercises; or pick "⚙ Manage Programs…" for the rest — + NEW
PROGRAM, a 👁 to view any program's full day-by-day exercise breakdown
without switching to it or editing anything, a pencil to rename any
program, and a delete button on the inactive ones (the active program
can't be deleted — switch away first, then delete it from there). In
that same delete button's spot, the active program instead gets a
↺ RESTART button — for a week like a planned deload or 1RM-testing week
where you deliberately skipped the actual program, this resets today
back to Day 1: the day/week counter and the %1RM phase (back to Month 1
of 3) start over from today, while every logged workout, badge, and 1RM
number stays exactly as it was — nothing gets deleted, it's purely a
reset of where the 12-week clock thinks you are. Confirms first, since
it changes how "missed" days are counted from here on. 👁
VIEW is read-only and safe to poke around in even mid-workout — no
LOAD, no edits, just every day's exercises with their sets × reps (or
current phase's %1RM for phased lifts), so you can see what a program
actually involves before committing to it. It always shows the real
current state, not a stale snapshot — viewing the active program
reflects whatever you've edited it to since it was last switched to.
No separate card, menu, or EDIT button cluttering the page — one small
dropdown covers switching, viewing, editing, and managing, and an EDIT
PROGRAM card only appears when you're actually using it. Two programs come bundled: Mike O'Hearn's 12-Week Power Bodybuilding (the original %1RM
default) and a second Upper/Lower Powerbuilding split, trained Monday,
Tuesday, Thursday, Friday (Wednesday/Saturday/Sunday are rest). All 4
main lifts — incline bench, back squat, standing overhead press,
deadlift — are now %1RM-phased on this program too, same 3-month/75%
→80%→85% structure as the other program, just with its own 1RMs and
rep scheme (6/5/4 reps for the first three, a flat 5/5/5 for deadlift).
Incline bench and deadlift run 5 sets; back squat and overhead press
stay at 4. Upper A/B each carry one cool-down stretch video covering
the full upper body in a single ~5-minute routine (rather than a
separate video per muscle group, which added up to too long a
cool-down for a day that trains everything at once); Lower A/B each
carry two — Legs and Back — reusing the same two videos already bundled
with the other program, since deadlift/back-extension-style posterior
chain work on a leg day benefits from both.
+ NEW creates a blank program and drops you straight into EDIT mode to
build it out with the same Add Day/Add Exercise tools used everywhere
else — there's no separate "custom program" flow, building your own
program from scratch already looked like this.

A program can carry its own PROGRESSION NOTES — free text at the top
of EDIT PROGRAM, above the day list, for whatever general guidance
doesn't belong on one specific exercise (when to bump a lift's 1RM,
how pull-up/chin-up progression works, etc.). It's saved per program,
same as everything else in EDIT PROGRAM, and starts blank for a
program that doesn't set one.

Most exercises have one rest time, used between every set including
the last. Some genuinely need two different numbers — a longer pause
after an exercise's final set than between its own sets, to recover
before moving on to something else entirely (or, in a superset, to
line up the two exercises' own rest so the whole paired block rests
once per round instead of twice). That second number is `restAfter`:
whichever exercise's rest the timer reaches for depends only on
whether the set you just finished is the exercise's last one, and
everything else about the timer (the −15/+15/Skip controls) works
exactly the same either way.

Switching programs is a swap, not a merge: whichever program is active
owns "the program" everywhere in the app (Edit Current Program, the Home
schedule's workout line, trophies' Phase-Complete conditions) exactly like
before this feature existed. Editing the active program and switching
away saves those edits back into that program's own saved slot before
the new one loads, so nothing is lost either direction. A program's
first activation stamps today as its own start date — switching to a
program you've already run before picks its original start date back
up, so its week/month count keeps going rather than resetting.

Exercises that are genuinely the same lift across programs (incline
bench, back squat, deadlift, standing overhead press) use the same
canonical names the app already merges FitNotes and program history
under, so switching programs doesn't fragment the 1RM chart the way two
different names for the same lift used to.

A progress widget leads that first card, above the day chips, carrying
the active program's name (small — that name is the switch/edit/manage
dropdown described above, not a big heading) plus week X of 12 (and a
month counter, for either program's phase/month-based lifts) and its
progress bar all together — so the top of the Workouts tab tells you at
a glance which program you're running and how far into it you are,
gives you a way to change it, and only then shows the day chips below,
with no section titles or extra labels in between.

## Preview any day from THIS WEEK
The day chips in THIS WEEK aren't just a logging streak anymore — tap
one and an EXERCISES card right below THIS WEEK shows that
day's planned exercises (sets × reps, phased %1RM where it applies) and
a START / LOG THIS WORKOUT button, so you can check what Friday looks
like, or catch up on a day you skipped, without leaving the Workouts
tab. It's titled TODAY'S EXERCISES when the selected day is today, or
e.g. FRIDAY'S EXERCISES otherwise. The tapped chip highlights solid to
show it's the one being previewed, while today's own chip keeps its
thin outline regardless of what's selected, so you can always tell
"today" and "what I'm looking at" apart even when they're different
days. Days with nothing scheduled (rest days, or days a program doesn't
use) show a simple "no workout scheduled" message instead. This card is
hidden while editing the program, since you're already looking at every
day's exercises there.

Each chip also carries a small bodypart icon above the day name showing
which muscle group that day trains — chest, legs, shoulders, arms, back,
or a plain bar for a rest day / a day with no exercises. It's detected
the same way the Chest Champion/Back Builder/etc. trophies are: by matching
the day's actual exercise names against each bodypart's keywords and
picking whichever one shows up most, so it works for any program (not
just the bundled ones) and updates automatically if you edit a day's
exercises.

‹ and › above the chip strip step it a week at a time — THIS WEEK,
NEXT WEEK, LAST WEEK, and beyond that "WEEK OF <date>" — so you can
scroll ahead and preview e.g. next week's Tuesday without waiting for
it to arrive. A day stays selected across the jump, so picking Tuesday
then tapping › once lands you exactly on next week's Tuesday. For a
phased lift the numbers shown are whichever phase that future date
actually falls in (not today's), so the preview is accurate even
across a phase boundary a few weeks out. Any week besides THIS WEEK is
preview-only — the START/LOG or VIEW/RESUME button is replaced with a
note saying to switch back to THIS WEEK to actually log something,
since logging always stamps today's real date regardless of which
day's exercises you're looking at.

## Levels and trophies
A quiet level indicator sits under the date on Home — level number, title,
and a thin XP bar. Tapping it jumps straight to a new Trophies tab under
Progress, and Home's own TROPHIES card (see above) surfaces your most
recent earned trophies without that extra tap. XP comes from finishing
a workout (50, or 25 if finished early with sets still unchecked), logging
Insanity (30), or logging bodyweight (5); each level costs a bit more XP
than the last. Level titles: 1–5 Titan, 6–10 Gym Rat, 11–20 Conqueror,
21+ Juggernaut.

28 trophies cover real strength milestones (a main lift crossing 225/315/405
lb estimated 1RM), lifetime volume (250k/500k/1M lb), a 10,000 lb single
session, PRs (first one, and one on all three main lifts in the same
week), streaks (water or protein targets hit 7 days running), program
milestones (each 4-week phase finished, 100 workouts logged), your first
logged workout, 20 workouts that trained each bodypart
(chest/back/legs/shoulders/arms, detected from the exercises actually
logged that session — works across any program, not just one specific
split), bodyweight milestones off your own weigh-ins (5 lb and 10 lb
gained since you started logging, and crossing 200 or 220 lb), and a few
tied to features already in the app — reopening a finished workout and
completing it, logging something with + ADD EXERCISE that wasn't on the
plan, and finishing 10 workouts with every set checked off.

22 of the 28 use real commissioned trophy artwork (`badges/*.png`,
200×200) — full color once earned, desaturated and dimmed while locked,
matching the pack's own spec. The other 6 (Hat Trick, The Comeback,
Freelancer, and the three Phase Complete trophies) have no matching art in
the pack and fall back to a code-drawn shield — a radial gradient colored
by category (copper for strength, blue for volume, gold for PRs, green
for consistency, purple for grit, silver for program) with a soft glow
and shimmer once earned, outlined and muted while locked, so the whole
grid still reads as one consistent set even where the art runs out.

Tap an earned trophy and a popup — bigger icon, more room to breathe —
opens with the trophy's own criteria spelled out (e.g. "Logged a
bodyweight of 200 lb or more") right under the art, so it's never just
a name and a date. Below that it shows exactly what earned it in place —
the exercise, weight × reps, and PR type for a lift trophy; the workout
and its volume for a volume trophy; the streak length; how many
bodypart-matching workouts; whatever's actually relevant to that trophy —
with an optional VIEW FULL WORKOUT button if you want more context,
rather than always dropping you into History to go find it yourself.
Unlocking one (or several at once) shows as a plain toast, same style as
"Workout saved."

Six achievements from the source trophy pack (carbs, calories, meal
prep, recovery days, sleep, and a bodyweight goal target) aren't wired
up — each needs a tracking feature the app doesn't have yet (carb
logging, a meal-prep concept, sleep logging, a settable goal weight),
not just an image. Their artwork is still bundled in `badges/` for
whenever those features exist.

Everything here counts from the day this feature shipped onward only —
none of it scans the 7 years of bundled FitNotes history or backfills
anything, so nothing unlocks in a pile the first time you open the app.

## Insanity calendar
The "7:30 PM Insanity" line on the Workouts tab shows the actual named
workout due that day — e.g. "Plyometric Cardio Circuit" — computed from
the real Insanity calendar and a recorded start date, not just a generic
"planned" placeholder. The bundled calendar covers the complete 63-day
program exactly as published — Month 1 (Weeks 1–4), Recovery Week, and
all of Month 2 (Weeks 6–9), all 6 training days a week (Monday through
Saturday, Sunday is the only rest day) — including every Fit Test day.
Nothing in the calendar is skipped or substituted: each of the 54
workout days maps to its own real day, Fit Test included. The LOG
button is blue/primary so it's easy to spot. Tapping it records that
day's specific workout name, visible later in History (Progress →
History is currently hidden from the tab bar, but the same underlying
day view is still reachable from the Workouts/Food calendars) — an
accidental tap is fixable via the Undo button that replaces LOG once
logged (Workouts tab), or a delete (✕) button on any Insanity entry in
History or the Workouts tab's Workout History list.
The first two weeks (before this feature existed) were backfilled once
with the real dates/workouts already done, at 7:30 PM each, via a
one-time additive migration that never overwrites a real logged entry
if one already exists for that date.

Forgetting to tap LOG no longer costs you the record. Any past scheduled
Insanity day with no entry is counted as outstanding, and the Workouts tab
shows a "N past Insanity days not logged — CATCH UP" prompt when there are
any. CATCH UP lists each one with the workout that was actually due that day,
every day ticked by default; untick anything you genuinely skipped and log
the rest in one tap, stamped 7:30 PM. Today is deliberately never included,
since the 7:30 PM session may not have happened yet — that stays the normal
LOG button. A one-time migration also caught up everything outstanding from
the program start through yesterday, additively, so no day that was already
logged had its entry or its name touched.

Insanity is now a per-program setting rather than a fixed always-on
feature: open Edit Current Program (the program-name dropdown inside
THIS WEEK's progress widget on the Workouts tab) and there's an
Insanity Cardio ON/OFF toggle at the top, above the day list. Turning
it OFF removes the Insanity line from the Workouts tab and silences the
missed-days CATCH UP nudge, for whichever
program is currently active — nothing already logged in Progress →
History is touched. Turning it back ON (for that program or after
switching to a different one) picks the calendar right back up from
INSANITY_START, so switching it off for a while and back on later just
means those in-between days show up as outstanding the next time CATCH
UP runs, same as any other missed day.

## Tapped FINISH too early
Any finished workout can be reopened and completed — nothing is locked once
it's saved. The summary that pops up the moment you finish (and the same
summary reached later from Workout History) has a
"+ REOPEN & ADD SETS" button that drops the workout straight back into the
live session screen with everything you already logged still checked off.
Finish the sets you missed and hit FINISH again. It files back as the same
workout — original date kept, time added onto the original duration — rather
than a second entry, so volume and 1RM charts stay honest. Reopening is
refused (with a reason) if a different workout is already in progress, so a
live session can never be clobbered.

Reopening never puts the already-saved workout at risk. Hitting Cancel on
a reopened session — even after leaving it running overnight — only
discards whatever changes were made since reopening; the workout as it
was already saved is untouched, and its Cancel confirmation says so
explicitly (a plain new workout's Cancel still deletes it outright, since
nothing was saved yet).

FINISH also guards against the mistake in the first place: if any work sets
are still unchecked, it asks before saving and tells you how many.

+ Add Workout (Workout History, above the calendar) backfills a workout
you know you did but never got logged — including one lost to the exact
Cancel-after-reopen mistake above, from before this fix existed. Give it
a date, a name, and an optional note explaining what happened or what
you remember, and it shows up immediately: a green checkmark on that
day's calendar cell, and the note front-and-center both in the day
pop-up and the workout's own detail view. No exercises or sets are
required — it's a placeholder marking the day as trained, not a full
log — but REOPEN & ADD SETS still works on it if you want to fill real
numbers in later.

## Main workout features
- Mon–Fri workouts prebuilt and automatically selected by weekday, fully editable from the Workouts tab (the program dropdown's Edit Current Program option): rename days, add/remove exercises, reorder exercises within a day (↑/↓ next to each one), add/remove whole days, change sets and rep ranges
- Each training day has its own accent color (a small dot next to it in
  the Workouts tab list) that carries through into that day's session
  screen — the header, progress bar, and FINISH button all pick it up —
  so Chest, Legs, Shoulders, Arms, and Back each feel visually distinct
  instead of the whole app running on one color
- 7:30–8:15 AM Body Shop Fitness schedule + 7:30 PM Insanity quick log
- Individual +/- controls for weight and reps on every set
- Copy Previous Set and Copy Last Workout
- Add/delete sets, warm-up toggle, optional RIR/RPE, a plate calculator,
  skip/substitute/reorder exercises. The warm-up/RIR-RPE/plates/delete row
  per set is collapsed behind a small "⋯" by default so a normal set is
  just one compact line — tap it to expand. A collapsed set still shows a
  small WARM or RIR/RPE tag next to its number if either is set, so
  nothing's hidden silently. PLATES shows the per-side breakdown (standard
  45 lb bar, 45/35/25/10/5/2.5 lb plates) for that set's current weight —
  a flag if it's lighter than an empty bar, or a leftover-weight note if
  it doesn't divide evenly into standard plates
- One-tap set completion + automatic rest timer that floats fixed on screen
  (not just sticky within the top of the page) so it stays visible while
  you scroll down to whichever set you're actually working on
- Optional cool-down stretch video(s) per training day (Anabolic Aliens'
  static stretching series, one per day — Arms gets both a biceps and a
  triceps link since it trains both), shown as a button at the very end of
  the session after the last exercise. Tapping it plays the video right in
  an in-app modal (embedded YouTube player, autoplay) instead of jumping out
  to the YouTube app/tab — closing the modal drops you straight back into
  your session. While that video modal is open, the app holds a screen
  wake lock so the phone doesn't dim and background the app mid-stretch
  the way an embedded (non-fullscreen) video can if the OS doesn't
  otherwise realize something's still playing; it releases the instant
  the modal closes, however you close it. Add, relabel, or remove any
  day's videos from Edit Current Program ("+ Add Stretch Video")
- **+ ADD EXERCISE**, always visible at the bottom of every session's
  exercise list, for anything outside the planned day — an extra
  bodypart, a one-off movement you felt like doing, whatever. Opens a
  search box over the same usage-sorted exercise list from Progress →
  Exercise Progress, or "+ Custom Exercise" for something not logged
  before. Picking one drops a new card into the current session with 3
  empty sets (reps and starting weight seeded from that exercise's last
  performance when there is one), right alongside the planned exercises —
  same FINISH button, same saved workout, no separate entry to track
- Autosave and Resume Workout
- Workout timer and completion progress
- Real FitNotes history bundled for previous-performance comparisons, blended
  with your own in-app logged sessions so "last performance," suggestions,
  and PR flags stay current instead of freezing at the bundled data. Loads
  as JSON in the background after the app first renders, so this ~450 KB
  dataset never delays getting to the Home screen
- Load/rep PR flags on newly completed work sets — a PR triggers a
  full-screen celebration the instant you tap the set done (the
  exercise, weight×reps, and whether it's your heaviest or highest-rep
  set ever), auto-dismissing on its own after a couple seconds so it
  never blocks logging the next set. The set itself keeps a gold
  checkmark and a small "LOAD PR"/"REP PR" tag right on its row
  afterward, so it's still obvious later in the session, not just in
  the moment. The post-workout summary carries this through too — a PR
  set gets its own bold gold line instead of being appended as small
  text alongside every other set, and the "N PRs today" pill actually
  does something when tapped: jumps to and briefly highlights the first
  PR exercise in the list
- Exercise notes and workout history
- No post-workout review form
- No fake current-app workout history seeded

## App updates
As a PWA, the app serves itself from the service worker's cache by
default, so a new deploy doesn't necessarily reach an already-open or
installed app right away. The app checks for a newer service worker
on load and whenever it comes back into the foreground
(`visibilitychange`). When a genuinely newer version takes over — not
on first-ever install, just real updates — a small banner appears at
the top ("🔄 New version ready") with a REFRESH button that reloads
to pick it up. It's a visible tap, not a silent auto-reload, so you
always know when it happened instead of the app quietly changing
underneath you. If an update still doesn't show up after fully
closing and reopening the app, that points to something deeper than
normal cache staleness (e.g. the service worker itself failing to
re-fetch) rather than this banner just not having fired yet.

## Deployment
Upload the contents of this folder as static assets to Cloudflare Pages/Workers Static Assets or any static host. `index.html` is the entry point.

## Local testing
Run `python -m http.server 8000` inside this folder and open http://localhost:8000.
