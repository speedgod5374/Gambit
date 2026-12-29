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
