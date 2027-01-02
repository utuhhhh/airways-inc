# ✈️ Airways Inc.

An airline management game that runs in the browser. Pick any year from 1946 onward and any city in the world, start an airline there, and try to keep it alive among computer-run rivals that follow the same rules as you.

▶️ **[Play the game](https://utuhhhh.github.io/airways-inc/)**. Free, nothing to install, no account. It needs a laptop or desktop.

*This page describes release **v1.4.0** (2 Jan 2027).* The game is still being developed and changes often. When something breaks, the 🪳 button in the corner of every screen sends a report.

<img src="docs/screenshots/00-start-screen.png" width="720" alt="The start screen: found a new airline, take over a struggling one, or play a scenario">

## What kind of game this is

A slow and detailed one. You choose routes, buy or lease aircraft, set fares and departure times, hire crews and watch the bank balance. There is no timer and no winning screen. A game ends when the money runs out or the board fires you.

Found a new airline in seven short steps, take over a failing one for $1, or play one of 11 scenarios with a goal and a deadline. If you can't choose, one button picks a year and a city for you.

<img src="docs/screenshots/01-home.png" width="720" alt="The Home page of a big London airline in 2023: what needs a decision, the week's figures, the live map and today's flights">

| 🛬 **3,141** airports | 🏙️ **2,731** cities | ✈️ **315** aircraft types | 🌍 **230** countries and territories |
|:---:|:---:|:---:|:---:|

## 🏢 Rivals that work like real airlines

Every game creates its own rival airlines, with different names, home cities and networks each time: around 300 in a 2019 game, around 125 in 1946. All of them are invented. No real airline appears in the game.

Rivals pay the same fuel prices, rents and taxes as you, and need the same approvals and bank loans. They wait for the same leased aircraft and the same route approvals. They advertise, sign fuel contracts, buy and sell aircraft, open bases and pay for their accidents by the same rules. They add flights where planes are full and cut them where they are empty. They match your fare only when their own seats go unsold. Some go bankrupt, and new ones are founded where travellers have nobody to fly with.

<img src="docs/screenshots/07-rivals.png" width="720" alt="The Rivals page in a 2019 game: 336 rivals with their bases, fleets, routes, passengers and health">

## 📅 From 1946 into the future

Start in any year from 1946 to 2026. The game does not stop at 2026.

<img src="docs/screenshots/03-year.png" width="720" alt="Choosing a start year: 1958, with the world's passengers, fuel price, loans and prices of that year">

Each period plays differently. In 1946 the aircraft are piston airliners with 20 to 60 seats, and long routes need fuel stops. Jets arrive, then widebodies. Until deregulation, routes abroad need government approval and many fares are fixed. Countries appear and disappear, airports open and close, and fuel, wages and fares follow the year.

Oil shocks, recessions, wars and the pandemic are all there, but the big events move a little from game to game, so the history book is not a cheat sheet. After 2026 each game draws its own future.

In the Cold War, Soviet and Chinese airspace is closed, so Europe to Tokyo goes the long way by Anchorage. The Countries page shows the rules of the day: who may fly where, taxes, loans, airports and airlines.

<img src="docs/screenshots/08-countries.png" width="720" alt="The Countries page: a world map of 2023 colored by how many people fly">

You choose how close it stays to the real past. A free market with real events but no red tape, strict real history, alternate history with invented events, or a sandbox with no rules and no game over. Each rule and each kind of crisis also has its own switch.

## 🛩️ Aircraft drawn one by one

All 315 aircraft types have their own drawing, made from their real measurements and painted in your airline's colours. Pick a ready-made look, or choose the paint scheme, logo and lettering yourself.

<img src="docs/screenshots/04-aircraft-market.png" width="720" alt="The Aircraft market in 1958: a Constellation in the colors of a Chicago airline, with its versions, prices and range">

Lease or buy, new or used. A newer generation of an aircraft you already fly costs less to add than a new family, because its pilots need only a short course.

<img src="docs/screenshots/05-your-aircraft.png" width="720" alt="Your aircraft: a fleet of 148, a line for each type and a card for each aircraft">

## 🗺️ Routes with a stop, and days with many cities

A long route can land on the way and sell seats on each part, where the traffic rights of the time allow it. An aircraft can fly on from one city to another and be home by evening.

There are also 80 seaplane bases, with floatplanes and the big flying boats of the 1940s and 1950s.

## 🧳 Passengers who make their own choices

Demand is built from real figures: populations, incomes, tourism and airport traffic back to 1946.

People live in cities, not in airports. Each airport draws travellers from the area within driving distance, and where two airports are close, people pick the one with the better flight.

For each trip, business travellers, holidaymakers and budget travellers weigh the fare, the departure time, the number of flights, a nonstop against a connection, and the airline's reputation. Some take the train. Some stay home. Add seats where rivals already carry everyone who wants to go, and the planes fly half empty.

<img src="docs/screenshots/02-new-route.png" width="720" alt="New route from Madrid in 2019: cities ranked by what a route would earn, with passengers a week and how crowded each one is">

Fares and services have a page each. On Easy the game shows the best fare. On Hard you find it yourself.

<img src="docs/screenshots/06-fares.png" width="720" alt="The Fares page of a London airline: fare level by class, the likely profit, and which travellers it suits">

Food, lounges and extras have their own page, with your airports and what each choice costs.

<img src="docs/screenshots/10-services.png" width="720" alt="The Services page of a London airline: its airports, the lounge and the priority lane at Heathrow">

Design each cabin from above, then fit it on one aircraft or on every aircraft that shares it.

<img src="docs/screenshots/09-cabin.png" width="720" alt="Cabin and upgrades: an aircraft cabin seen from above, with seats, screens and upgrades to choose">

## The rest of the job

| | |
|---|---|
| 🕐 **Timetables** | departure times, night curfews |
| 🛩️ **Fleet** | new or used, bought or leased, cabins class by class, maintenance, your own paint |
| 🎫 **Customers** | fares per class, bag and seat fees, catering, marketing, reviews |
| 👩‍✈️ **People** | pilots, cabin crew and engineers, pay claims and strikes |
| 🏦 **Money** | bank loans, fuel contracts, income tax, full accounts for every airline |
| ⚠️ **Trouble** | weather, breakdowns, accidents, and crises that ask how you respond |

## 💻 What you need

- A recent laptop or desktop with 8 GB of memory. Chrome and Edge run it best; Firefox and Safari work. Phones are not supported.
- A couple of minutes for a new game to build its world.
- Nothing else. There is no server behind the game. Saves stay in your own browser and can be downloaded as a file.

## 🤖 How it is made

Airways Inc. is made by one person. The code is written with Anthropic's Claude models in Claude Code: Claude Fable 5.2 for planning and reviews, Claude Opus 5.5, Claude Opus 5.6 and Claude Sonnet 5.5 for building. The rules and design are decided by the developer. The data comes from public sources.

## 🔜 Coming next

- Fixes for what players report about this version.

## 📦 Later

- Cargo: freighters and cargo-only airlines.
- Finance: a stock market, shareholders and dividends.
- Airline groups: daughter airlines, mergers and alliances.

## Release notes
<!-- releases:start -->
<details>
<summary><b>Release notes</b> — 76 releases, latest <b>v1.4.0</b> (2 Jan 2027). Click to open.</summary>

| Release | Date | What changed |
|---|---|---|
| **v1.4.0** | 2 Jan 2027 | Your airline's own history, letters from your people, sounds, and long-haul starts that no longer make you rich at once |
| **v1.3.0** | 31 Dec 2026 | Scheduling rebuilt, rivals with a character, and a free market |
| **v1.2.4** | 27 Dec 2026 | Clearer new-game setup, better pages on big screens, and fixes from the full test set |
| **v1.2.3** | 27 Dec 2026 | New route page and newspaper, maps you can move, flight hours that consider rivals, step by step end of Soviet travel |
| **v1.2.2** | 26 Dec 2026 | A new Rivals page, cabins class by class, and no more charter airlines |
| **v1.2.1** | 26 Dec 2026 | The big page refresh, passengers who react to your changes, and rivals that differ in every game |
| **v1.2.0** | 25 Dec 2026 | Flights with a stop, multi-city days, a Countries page, seaplanes, and your own version of history |
| **v1.1.0** | 25 Dec 2026 | Every aircraft redrawn, new pages for fares, marketing and aircraft, and one set of rules for everyone |
| **v1.0.0** | 24 Dec 2026 | A new name, a new look, and rivals that play by your rules |
| **v0.9.25** | 20 Dec 2026 | Real fares from 1946, fairer early years, new map borders and relief |
| **v0.9.24** | 15 Dec 2026 | Start any year from 1946, a new start screen, airline scorecard, and many new ways to run your airline |
| **v0.9.23** | 8 Dec 2026 | Demo: new bottom bar, clearer route finder, Europe in the 1990s, COVID years by country, and many fixes |
| **v0.9.22** | 4 Dec 2026 | Demo: tutorial guide, more realistic trips abroad, rent and grounding fixes |
| **v0.9.21** | 3 Dec 2026 | Free browser demo: start 1990–2026, 5 game years, honest Find routes, random big-city start, faster months, many fixes |
| **v0.9.20** | 22 Nov 2026 | Links between pages, new Finances figures, friends' bug fixes |
| **v0.9.19** | 18 Nov 2026 | Exact flight times, rebuilt pages, income tax, slots and era fares |
| **v0.9.18** | 17 Nov 2026 | Your timetable, your times: new route-times editor, rivals give way, clearer screens |
| **v0.9.17** | 16 Nov 2026 | History-true costs and fleets, cargo moves out, choose your rivals |
| **v0.9.16** | 12 Nov 2026 | Real short trips, low-cost airports, crisis recovery |
| **v0.9.15** | 11 Nov 2026 | Crisis choices, deeper downturns, rival fixes |
| **v0.9.14** | 11 Nov 2026 | New airlines by region, pages match the new designs |
| **v0.9.13** | 11 Nov 2026 | Short trips and fares, every airport flown, rivals survive 2020 |
| **v0.9.12** | 10 Nov 2026 | Find routes rebuilt, redesigned pages, early-era history |
| **v0.9.11** | 9 Nov 2026 | Wider pop-ups; Find routes rows with rivals and travellers; route pop-up tidied |
| **v0.9.10** | 9 Nov 2026 | New top and bottom bars; Maintenance page rebuilt; Ground services; lessor offers in Get an aircraft; many screen fixes |
| **v0.9.9** | 9 Nov 2026 | Fuel stops on long routes; cleaner look on every screen; Brazil regions; shorter runways; rivals on short routes; old saves fixed; many fixes |
| **v0.9.8** | 8 Nov 2026 | Departures spread 5 min apart; Boarding & cleaning Apply per type; Save button; map bubbles grow on zoom; When it flies in the route pop-up; fixes; all text in one place for translation |
| **v0.9.7** | 8 Nov 2026 | Rivals announce their moves; 52 new airports; What's new window; better estimates; real runway lengths; busier 1950s; a year of statistics; used prices fall after production ends |
| **v0.9.6** | 8 Nov 2026 | Aircraft rents by year: older types like the A340 and 747-400 rent like new aircraft when new; rent falls slower with age and faster once a type is out of production |
| **v0.9.5** | 7 Nov 2026 | Rival airlines fly from day 1 again (their figures on day 1 were empty); failing checks fixed |
| **v0.9.4** | 7 Nov 2026 | Timetable rebuilt: drag a flight to another day or aircraft; route set-up suggests departure times with both legs; Group by on Your routes and Your fleet |
| **v0.9.3** | 7 Nov 2026 | Planned turnaround per aircraft type; asks whether routes already flying follow; a route's own turnaround in route set-up and the route pop-up |
| **v0.9.2** | 7 Nov 2026 | Route estimates before aircraft rent; friends' reports 58–117 fixed |
| **v0.91.1** | 7 Nov 2026 | Bars swapped: money, date and speeds at the top; quick pages and search at the bottom; all centred |
| **v0.92** | 7 Nov 2026 | Search field in the top bar, side menu shows every page with icons, Calendar next to Inbox, bottom bar centred |
| **v0.91** | 7 Nov 2026 | Rebrand with two colours, route money a week, lease call-off costs the deposit, crews hired for you below level 6, 'what changed' names fares and costs |
| **r38** | 7 Nov 2026 | Leases arrive sooner (3–7 days used, 10–14 new or widebody); computer airlines' leases wait too |
| **r37** | 7 Nov 2026 | Start year without the typing box; no real airline names in seat and website descriptions |
| **r36** | 7 Nov 2026 | Friends' reports 27–57: bottom bar, presets-only start screen, Market compare and fixes, Find routes sort/search/all airports, leases arrive in 1–4 weeks |
| **v0.9a** | 6 Nov 2026 | Version 0.9a: no real airline names left in the history news source files |
| **v0.9** | 6 Nov 2026 | Version 0.9: the whole world playable from 1946 in most areas; history news source files cleaned (decision 411) |
| **r35** | 6 Nov 2026 | Plain names for branded events (Olympics and World Cups keep theirs); history news told twice merged into one; scenario intros without real airline names |
| **r34** | 6 Nov 2026 | New side menu (one bar, categories drop their pages on hover, airline badge) and new top bar (quick pages, cash and clock, level, speeds with Next); phone tab bar |
| **r33** | 6 Nov 2026 | History: the Middle East, China/Hong Kong/Taiwan/Macau/Mongolia and West and Central Africa playable from 1946, with their own growth curves (H5, H7, H11) |
| **r32** | 6 Nov 2026 | Levels 1–20 with ranks and a level-up screen, Coming up page and event news, one impact block everywhere, Staff on one page with union claims |
| **r31** | 6 Nov 2026 | UI rebuild R12–R14: new start screen, rethought Bank, Shareholders, Career, My airline, Progress, Ctrl K search |
| **r30** | 6 Nov 2026 | Friends' reports 23–26: new-route aircraft order, 🪳 back bottom-left, scrolling news ticker, range and fuel on plane cards; news when aircraft go on sale, stop production or leave service |
| **r29** | 6 Nov 2026 | Find routes: a 777 or A350 from a hub now finds long-haul routes (cargo and connecting fares counted); India 1953–1993 one airline per route |
| **r28** | 6 Nov 2026 | UI R6–R9: route, aircraft, airport and rival pop-ups; new route in three steps; Get an aircraft replaces Buy & lease; History H2 (Canada, Mexico, Central America from 1946), H5, H6, runway history |
| **r27** | 6 Nov 2026 | UI rebuild R3–R5 merged with the latest world: Home, Statistics, full-screen map, Inbox with four levels and the guided first month, skip summary, 14-day timeline, live ticker |
| **r26** | 6 Nov 2026 | UI rebuild R3–R5: Home with live map and data wall, Statistics, full-screen map, Inbox with four levels and the guided first month, skip summary, 14-day timeline and live ticker; top bar fixes |
| **r25** | 5 Nov 2026 | New look: side menu with the date and clock, new top bar (pause, ▶, ▶▶, ▶▶▶ and Skip to the next event), pop-ups that stack, Inbox and Statistics pages; history from 1946 in the United States and South America |
| **r24** | 5 Nov 2026 | QA fixes from friends' reports: Timetable from level 1, 1× = 10 min a day, widebodies in Find routes (A–Z), no paid seat choice before 2006, loan repay asks first, maps stay inside their edges, charter cards without the reference type; runway lengths checked against Wikipedia (Cluj 2,100 m and 222 more) |
| **r23** | 4 Nov 2026 | The whole world: Oceania and Sub-Saharan Africa join; every country has an airport |
| **r22** | 4 Nov 2026 | 🪳 Report a problem is now a floating button in the bottom-left corner of every screen |
| **r21** | 4 Nov 2026 | 🐞 Report a problem: tips on writing a report; first release with the button online |
| **r20** | 4 Nov 2026 | 🐞 Report a problem button in the top bar: one line, sent to the owner's bug-report form with the release, game date and page |
| **r19** | 4 Nov 2026 | All of Asia: China, Japan, the Koreas, Taiwan, Southeast Asia, Siberia and Central Asia now playable from 1990 |
| **r18** | 4 Nov 2026 | Small fixes: smaller saves, withdraw a route application, East German airline closes 1991, flight numbers no longer repeat, Open world rivals and wars, Prague in The Wall comes down |
| **r17** | 4 Nov 2026 | Two more scenarios: Pandemic 2020 and Gulf hub 1995 |
| **r16** | 4 Nov 2026 | Scenarios: The Wall comes down, Rescue a flag carrier, Low-cost revolution, Oil shock — a goal, a deadline and a medal |
| **r15** | 4 Nov 2026 | Accidents and incidents: small incidents, serious accidents and crashes at real-world rates for the year; insurance and reputation; rivals too; Safety card on My airline |
| **r14** | 4 Nov 2026 | Game modes: Real world, Open world (switch off route approvals, fixed fares, ownership rules, closed airspace) and Sandbox |
| **r13** | 4 Nov 2026 | Cheats in the ☰ menu: money, unlock everything, instant deliveries and refits, no breakdowns or strikes (using one stops achievements and level points) |
| **r12** | 4 Nov 2026 | My airline page: your airline as a rival sees it, each figure ranked against your competitors, identity and brand below |
| **r11** | 4 Nov 2026 | Getting an aircraft in six screens (maker, type, new or used, specs and options, cabin, registration) with the price at the bottom; saved cabins; registration ranges per aircraft family |
| **r10** | 4 Nov 2026 | UI pass: in-game dialogs instead of browser pop-ups; pay confirmations; new crew page; route settings as numbered steps; short sliders with typed values; dashboard tiles open full charts; Find routes tinted cards and hide switch; Gov't contracts; aircraft drawings redrawn (fin, cockpit, windows, freighters) |
| **r9** | 4 Nov 2026 | Reorganise all flights never adds slot or night problems; charter reminders 30 and 7 days before start; short-runway warning (London City); Find routes list follows the window |
| **r8** | 4 Nov 2026 | Charter airlines: short-notice contracts, and a new charter airline starts with one contract signed (decision 59) |
| **r7** | 4 Nov 2026 | Charter airlines get twice the tour-operator work (decision 58); fixed a crash loading games saved during a festival (B7); charter offers check runways (B8) |
| **r6** | 3 Nov 2026 | Levels come four times slower (owner's comment 26) |
| **r5** | 3 Nov 2026 | Government contracts (Europe): bid to fly subsidised routes to small and island airports; page under Network, opens at level 3 |
| **r4** | 3 Nov 2026 | Block 3: flights to one place spread over the day, Boarding & cleaning per aircraft type, Reorganise all flights, five named save slots; Services renamed Fares & extras |
| **r3** | 3 Nov 2026 | UI pass block 2: full-screen newspaper, Services (typical estimates, apply to flown routes?, route lock), Staff (tabs, pay per role, crews hired at once), slot fees, market built in the background, takeover map, rival cards, charter costs per type, Maintenance by family, brand colours and logos, drawings |
| **r2** | 3 Nov 2026 | UI pass block 1 (Find routes, route pop-up, Buy & Lease, Your fleet by type) and r1 play fixes (business fare estimate, takeover list and fleet ages, spares on 1-day checks, Rivals and Flight search from level 1, map labels by zoom) |
| **r1** | 3 Nov 2026 | Owner's play fixes (charters from day 1, approvals in a week, slots, night closures, start screen, dashboard), far cities in two halves |

</details>
<!-- releases:end -->

