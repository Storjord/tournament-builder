# 1. A Swiss bye is worth half a match point

Date: 2026-12-01
Status: Accepted
Issue: #2

## Context

Swiss tournaments in this app are usually 5 to 10 archers over 4 or 5 rounds. In an odd field one archer sits out each round with a **bye**. FIDE's Swiss rules award a pairing-allocated bye a full point, and the app did the same. It also counted the bye as a win against a same-score dummy in Sonneborn-Berger (FIDE tie-break regulations 2023, art. 16.4).

With so few rounds, a free full point is a large share of the maximum score, and it is handed out unevenly: with 7 archers, 4 get a bye and 3 never do. The organiser judged this too generous to bye recipients.

## Decision

In Swiss tournaments:

- A bye is worth **half a match point**.
- **Buchholz** still counts a bye as an opponent with the archer's own match points, so sitting out neither inflates nor punishes the tiebreak.
- A bye adds **nothing** to **Sonneborn-Berger**, which only rewards opponents actually beaten.
- Who receives the bye is unchanged: the lowest-scoring archer without one, tied by weakest qualification seed.

Single elimination is unaffected.

## Alternatives considered

- **Keep the full point (FIDE).** Rejected: too large an advantage in small fields with few rounds.
- **Zero points.** Rejected: punishes an archer for an odd-sized field they did not choose.
- **Give the bye to the top seed.** Rejected: it hands the leader a free point and pushes them further ahead.
- **Run odd fields as a full round robin.** Rejected: changes the round count and the format's character; out of scope.

## Consequences

- Match points, Buchholz and Sonneborn-Berger can be fractional; the UI shows halves without rounding.
- The pairing search widens its point-gap tolerance in half-point steps so an archer on 0.5 prefers opponents on 0 or 1.
- The app deliberately departs from FIDE here; the README says so, and FIDE references remain for BH and SB definitions only.
- An exhaustive check over every result for 5 and 7 archers shows that an unbeaten archer always finishes alone in first place, and that no two archers finish unbeaten.
