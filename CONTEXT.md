# Tournament Builder

Builds individual recurve archery tournaments, either as a single-elimination bracket or as a Swiss system, from a seeded list of archers.

## Language

### Archers and seeding

**Qualification seed**:
An archer's position in the entry list (1 is strongest), fixed before the tournament starts.
_Avoid_: Rank, ranking, seed number

**Fold pairing**:
Pairing the strongest remaining archer with the weakest, the second strongest with the second weakest, and so on (1 v 8, 2 v 7, 3 v 6, 4 v 5). Used for Swiss round 1, by qualification seed.
_Avoid_: Single-elimination seeding, high-low pairing

**Slide pairing**:
Pairing the top half against the bottom half in order (1 v 5, 2 v 6, 3 v 7, 4 v 8). Used within each equal-points group from Swiss round 2 onward.
_Avoid_: Top-half vs bottom-half

### Swiss

**Bye**:
A round in which an archer in an odd-sized Swiss field has no opponent. It is worth half a match point (see [ADR 0001](docs/adr/0001-half-point-swiss-bye.md)). It goes to the lowest-scoring archer who has not had one, tied by weakest qualification seed; in round 1 that is simply the weakest qualification seed.
_Avoid_: Buy, walkover, free round

**Match points**:
An archer's Swiss score: one per match won, plus half for a bye. Can be fractional (e.g. 2.5).
_Avoid_: Score, wins

**Buchholz**:
The sum of an archer's opponents' match points; the first Swiss tiebreak. A bye counts as an opponent with the archer's own match points.
_Avoid_: BH (except as a column heading)

**Sonneborn-Berger**:
The sum of the match points of the opponents an archer beat; the second Swiss tiebreak. A bye adds nothing.
_Avoid_: SB (except as a column heading), Neustadtl
