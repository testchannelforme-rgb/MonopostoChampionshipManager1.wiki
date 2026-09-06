📊 POINTS AND STANDINGS

Monoposto Championship Manager automatically calculates the Driver Championship and Constructor Championship from the race results stored in each season.

You do not need to manually add championship totals after every race.

The app uses the finishing positions, fastest laps and scoring rules saved for the championship.

━━━━━━━━━━━━━━━━━━━━

🔢 DEFAULT POINTS SYSTEM

The default scoring system is:

P1 — 25 points
P2 — 18 points
P3 — 15 points
P4 — 12 points
P5 — 10 points
P6 — 8 points
P7 — 6 points
P8 — 4 points
P9 — 2 points
P10 — 1 point
P11 — 0 points
P12 — 0 points
P13 — 0 points
P14 — 0 points
P15 — 0 points
P16 — 0 points
P17 — 0 points
P18 — 0 points
P19 — 0 points
P20 — 0 points
P21 — 0 points
P22 — 0 points
P23 — 0 points
P24 — 0 points

⚡ Fastest Lap — 1 bonus point

━━━━━━━━━━━━━━━━━━━━

✏️ CUSTOM SCORING

The points system can be changed for each championship.

Points can be configured independently for positions from:

P1 through P24

You can also change the fastest-lap bonus.

For example:

P1 — 30
P2 — 24
P3 — 20
P4 — 16
P5 — 12

or any other scoring structure supported by the app.

This makes it possible to create championships with different rules.

━━━━━━━━━━━━━━━━━━━━

⚡ FASTEST-LAP POINTS

The fastest-lap bonus is separate from normal finishing-position points.

Default:

Fastest Lap = 1 point

Example:

Driver A finishes P2.

P2 = 18 points

Driver A also records the fastest lap.

Fastest Lap = 1 point

Total for the race:

19 POINTS

━━━━━━━━━━━━━━━━━━━━

🏁 HOW RACE POINTS ARE CALCULATED

Each completed race is calculated using the championship scoring system.

Example result:

P1 — Driver A
P2 — Driver B
P3 — Driver C
P4 — Driver D
P5 — Driver E

Using the default scoring:

Driver A — 25
Driver B — 18
Driver C — 15
Driver D — 12
Driver E — 10

If Driver C records the fastest lap:

Driver C receives:

15 + 1 = 16 POINTS

━━━━━━━━━━━━━━━━━━━━

📊 DRIVER CHAMPIONSHIP

The Driver Championship ranks all 24 drivers.

The standings can display:

• Position
• Driver
• Team
• Points
• Wins
• Podiums

Example:

1 — Driver A
Scarlet Racing
142 PTS
4 Wins
7 Podiums

2 — Driver B
Nova Motorsport
136 PTS
3 Wins
8 Podiums

3 — Driver C
Velocity GP
121 PTS
2 Wins
6 Podiums

━━━━━━━━━━━━━━━━━━━━

🏆 CHAMPIONSHIP LEADER

The driver currently ranked P1 is the championship leader.

The leader is determined using:

1. Total championship points
2. Tiebreaker rules if necessary

The app can highlight the championship leader visually in the standings.

━━━━━━━━━━━━━━━━━━━━

➕ HOW DRIVER TOTALS ARE CREATED

A driver's championship score is the total of the points earned across completed races.

Example:

ROUND 1

P1 — 25 points

ROUND 2

P4 — 12 points

ROUND 3

P2 — 18 points

ROUND 4

P5 + Fastest Lap — 11 points

Total:

25 + 12 + 18 + 11

=

66 CHAMPIONSHIP POINTS

━━━━━━━━━━━━━━━━━━━━

❌ DNF AND POINTS

DNF means:

DID NOT FINISH

A DNF does not automatically determine a specific points value by itself.

The points awarded depend on the stored race result and championship scoring rules.

In normal use, a DNF that does not receive a classified points-paying position will score:

0 POINTS

The DNF is still recorded in the driver's statistics.

━━━━━━━━━━━━━━━━━━━━

🚫 DNS AND POINTS

DNS means:

DID NOT START

A DNS normally results in:

0 POINTS

The driver's DNS total is also recorded separately in their statistics.

━━━━━━━━━━━━━━━━━━━━

⚖️ EQUAL CHAMPIONSHIP POINTS

Two or more drivers can have the same number of championship points.

Example:

Driver A — 120 PTS

Driver B — 120 PTS

The app does not simply leave the ranking random.

It uses championship tiebreakers.

━━━━━━━━━━━━━━━━━━━━

🥇 DRIVER TIEBREAKER — STEP 1

The first tiebreaker is:

MOST WINS

Example:

Driver A:

120 PTS
3 Wins

Driver B:

120 PTS
2 Wins

Driver A is ranked higher.

━━━━━━━━━━━━━━━━━━━━

🥈 DRIVER TIEBREAKER — STEP 2

If both drivers have the same number of wins, the app compares:

MOST SECOND-PLACE FINISHES

Example:

Driver A:

120 PTS
3 Wins
4 Second Places

Driver B:

120 PTS
3 Wins
2 Second Places

Driver A is ranked higher.

━━━━━━━━━━━━━━━━━━━━

🥉 DRIVER TIEBREAKER — STEP 3

If wins and second places are equal, the app compares:

MOST THIRD-PLACE FINISHES

━━━━━━━━━━━━━━━━━━━━

🔄 CONTINUED COUNTBACK

If the drivers are still equal, the app continues comparing finishing positions.

The order is:

1. Most wins
2. Most P2 finishes
3. Most P3 finishes
4. Most P4 finishes
5. Most P5 finishes
6. Continue through the finishing positions

This is sometimes called a countback system.

━━━━━━━━━━━━━━━━━━━━

🧩 FINAL TIEBREAKER

It is possible for two drivers to have:

• Equal points
• Equal wins
• Equal second places
• Equal third places
• Equal finishing-position records

If they are still completely equal, the app uses a deterministic final fallback.

This prevents the standings from randomly changing order every time they are displayed.

━━━━━━━━━━━━━━━━━━━━

🏭 CONSTRUCTOR CHAMPIONSHIP

The Constructor Championship ranks the 12 teams.

Each team's championship score is created from the points earned by both of its drivers.

Example:

SCARLET RACING

Driver A — 84 PTS

Driver B — 61 PTS

Constructor total:

145 POINTS

━━━━━━━━━━━━━━━━━━━━

🏎️ TEAM POINTS PER RACE

Both drivers contribute to their team's race score.

Example:

ROUND 5

Driver A:

P2 = 18 PTS

Driver B:

P6 = 8 PTS

Scarlet Racing scores:

26 POINTS

for that round.

━━━━━━━━━━━━━━━━━━━━

⚡ FASTEST LAP AND TEAM POINTS

Fastest-lap points also contribute to the team.

Example:

Driver A:

P3 = 15 points

Fastest Lap = +1

Driver A scores:

16 points

Those 16 points count toward:

• Driver Championship
• Constructor Championship

━━━━━━━━━━━━━━━━━━━━

📊 CONSTRUCTOR STANDINGS

Constructor standings can show:

• Position
• Team
• Points
• Wins
• Podiums

Example:

1 — Scarlet Racing
244 PTS
6 Wins
13 Podiums

2 — Nova Motorsport
226 PTS
4 Wins
11 Podiums

3 — Velocity GP
207 PTS
3 Wins
10 Podiums

━━━━━━━━━━━━━━━━━━━━

🏆 TEAM WINS

A team win is recorded when one of its drivers wins a race.

Example:

Driver A wins for Scarlet Racing.

This contributes:

1 Driver Win

and also:

1 Team Win

to Scarlet Racing's statistics.

━━━━━━━━━━━━━━━━━━━━

🏅 TEAM PODIUMS

Every podium achieved by either driver contributes to the team's podium statistics.

Example:

Driver A — P1

Driver B — P3

Scarlet Racing records:

2 podium finishes

in that race.

━━━━━━━━━━━━━━━━━━━━

⚖️ CONSTRUCTOR TIEBREAKERS

If two teams have equal championship points, the same general countback principle is applied consistently.

The app compares stronger race results before using its deterministic final fallback.

This keeps constructor ranking stable and predictable.

━━━━━━━━━━━━━━━━━━━━

🔄 AUTOMATIC RECALCULATION

Standings are not stored as manually edited totals.

Instead, the app calculates them from the underlying race results.

This is important because race results can be corrected later.

Example:

ROUND 2 originally recorded:

Driver A — P1
Driver B — P2

You later correct it to:

Driver B — P1
Driver A — P2

The app recalculates the season.

Driver points change.

Constructor points may change.

Wins change.

Tiebreakers may change.

Championship positions may change.

━━━━━━━━━━━━━━━━━━━━

✏️ CHANGING THE SCORING SYSTEM

Scoring rules belong to the championship.

If the scoring system is changed, championship calculations use the updated rules.

This can affect:

• Driver totals
• Constructor totals
• Championship positions
• Points gaps

Always check the scoring system before beginning an important season.

━━━━━━━━━━━━━━━━━━━━

📈 POINTS GAP

The standings make it easy to compare championship contenders.

Example:

P1 — Driver A — 182 PTS

P2 — Driver B — 171 PTS

Points gap:

11 POINTS

This allows you to see how close the championship battle is.

━━━━━━━━━━━━━━━━━━━━

🏁 WHY EVERY FINISH MATTERS

Even a result that earns zero points can potentially matter for a championship countback.

For example, if two drivers finish the season completely equal on points and higher finishes, later finishing-position comparisons may be needed.

Accurate race results are therefore important throughout the full grid.

━━━━━━━━━━━━━━━━━━━━

📋 EXAMPLE DRIVER STANDINGS

After five rounds:

1 — DRIVER A
Scarlet Racing
94 PTS
3 Wins
4 Podiums

2 — DRIVER B
Velocity GP
88 PTS
1 Win
4 Podiums

3 — DRIVER C
Nova Motorsport
88 PTS
1 Win
3 Podiums

4 — DRIVER D
Scarlet Racing
71 PTS
0 Wins
2 Podiums

Driver B ranks above Driver C because the tiebreaker gives Driver B the stronger finishing record.

━━━━━━━━━━━━━━━━━━━━

📋 EXAMPLE CONSTRUCTOR STANDINGS

After five rounds:

1 — SCARLET RACING
165 PTS

2 — VELOCITY GP
148 PTS

3 — NOVA MOTORSPORT
136 PTS

4 — APEX RACING
112 PTS

Each total is created from the combined results of both team drivers.

━━━━━━━━━━━━━━━━━━━━

🏆 CHAMPIONSHIP DECIDER EXAMPLE

Going into the final round:

Driver A — 220 PTS

Driver B — 213 PTS

Driver B wins:

+25

Driver B total:

238

Driver A finishes P5:

+10

Driver A total:

230

Driver B becomes champion.

The standings update automatically after the final race is saved.

━━━━━━━━━━━━━━━━━━━━

🏭 CONSTRUCTOR DECIDER EXAMPLE

Before the final race:

Scarlet Racing — 390 PTS

Nova Motorsport — 382 PTS

Final race:

Scarlet drivers score:

18 + 8 = 26

New total:

416

Nova drivers score:

25 + 12 = 37

New total:

419

Nova Motorsport wins the Constructor Championship by:

3 POINTS

━━━━━━━━━━━━━━━━━━━━

📊 STANDINGS ARE BASED ON COMPLETED RACES

Only stored race results contribute to the calculated championship.

Upcoming races do not award points.

As more races are completed, the standings continue to evolve.

━━━━━━━━━━━━━━━━━━━━

🏠 HOME SCREEN STANDINGS

The Home dashboard can show the most important championship information at a glance.

For example:

🏆 CHAMPIONSHIP LEADER

Driver A
Scarlet Racing
182 PTS

🏭 CONSTRUCTOR LEADER

Scarlet Racing
321 PTS

This allows you to quickly see who is leading without opening the full standings page.

━━━━━━━━━━━━━━━━━━━━

💡 IMPORTANT

For the most accurate standings:

• Enter every race correctly
• Mark DNF and DNS correctly
• Select the correct fastest-lap driver
• Check the scoring rules
• Correct old results when necessary

You should never need to manually calculate or edit championship totals.

━━━━━━━━━━━━━━━━━━━━

🔁 THE CALCULATION FLOW

RACE RESULT

↓

FINISHING POSITION POINTS

↓

FASTEST-LAP BONUS

↓

DRIVER RACE TOTAL

↓

DRIVER CHAMPIONSHIP TOTAL

↓

BOTH TEAM DRIVERS COMBINED

↓

CONSTRUCTOR CHAMPIONSHIP TOTAL

↓

TIEBREAKERS APPLIED

↓

📊 UPDATED STANDINGS

━━━━━━━━━━━━━━━━━━━━

📚 RELATED PAGES

For entering finishing orders:

🏁 [[Race Results]]

For full season management:

🏆 [[Championship Guide]]

For driver and constructor information:

👥 [[Drivers and Teams]]

For detailed performance data:

📈 [[Statistics]]

━━━━━━━━━━━━━━━━━━━━

🏆 Points decide the championship.

⚖️ Results decide the ties.

🏁 Every position matters.