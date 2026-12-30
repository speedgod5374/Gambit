# ChessMog

A responsive chess site for friendly games, local play, and practice against Stockfish.

## Play

- Share an invite link with a friend and keep both browsers open during the game.
- Select a time control, side, and appearance.
- Play against Stockfish 18 Lite or review completed games with position evaluations and suggested continuations.
- Game history and appearance preferences are saved in the current browser.

## Deployment

The Publish ChessMog workflow bundles Stockfish 18.0.0 Lite from npm into GitHub Pages. Configure the publishing source as GitHub Actions.

Stockfish is available under GPLv3. The deployed engine directory includes the license and a reference to its upstream source.

Friend rooms use PeerJS and WebRTC. Network connectivity varies, and rooms are intended for casual games.

## Review and customization

Accuracy uses ChessMog's own engine-based estimates. PGN imports support one game from the standard starting position. SVG chess pieces and their license notices are bundled by the publishing workflow, along with the Lichess opening database. Peer connections use heartbeat checks and pause on detected disconnection. Both browsers must remain open for a friend game.

## Review grading v2

Move quality uses expected-score loss with published thresholds (0, 2, 5, 10 and 20 percentage points). The expected-score model uses a configurable approximate rating for both sides, defaulting to 1400; it is an independent heuristic, not a fitted Chess.com model. Stockfish 18 Lite performs a depth-12 pass and checks critical moves at depth 16, comparing the best and played moves from the same root position. Great recognizes uniquely strong defenses and conversions; Brilliant requires a sound material sacrifice in a verified engine line; Miss includes lost winning opportunities. Accuracy remains ChessMog's independent average move-quality estimate. Older saved reviews remain available and can be reanalyzed to update their accuracy trend.

Reference: https://support.chess.com/en/articles/8572705-how-are-moves-classified-what-is-a-blunder-or-brilliant-etc
