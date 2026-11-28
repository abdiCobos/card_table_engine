## 0.1.3

- `BlackjackTable.newRound` throws a `StateError` while a round is still being played (before,
  the bets on the table were lost).
- `TexasHoldemTable.addDeadMoney` between hands now goes to the next hand's pot (before,
  `startHand` threw it away). Dead money is cleared when the pot is paid.
- A natural blackjack on an odd bet is rounded down (a 25 bet returns 62, not 63).
- Decks and tables shuffle with `Random.secure()` unless you pass your own `Random`.
- `BotSituation.chipUnit` defaults to half the big blind, so bots size bets sensibly at small
  blinds (before: always rounded to 10). The README bot example passes `bigBlind`.

## 0.1.2

- `TexasHoldemTable.startHand` throws a `StateError` while a hand is still in progress
  (before, the chips in the pot were lost).
- `BlackjackTable.removeSeat` after a settled round no longer gives the bet back a second time.
- `BotDecision.toString` prints `call` / `raise +60` instead of `BotActionKind.call`.

## 0.1.1

- Links to the GitHub repository and issue tracker.
- New README: install, examples for every table, exact rules and options.
- Code formatted with the standard Dart style.

## 0.1.0

- First release.
- Cards, decks and multi-deck shoes; `cards('As Kd')` helper.
- Texas Hold'em: `HandEvaluator`, side pots (`PotCalculator`), `TexasHoldemTable` and `PokerBotBrain`.
- Blackjack: `BlackjackHand`, `BlackjackTable` (insurance, double, split, step-by-step dealing)
  and `BlackjackBotBrain`.
