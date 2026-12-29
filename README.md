# Gambit

A responsive chess club for friendly games, local play, and practice against Stockfish.

## Play

- Share an invite link with a friend and keep both browsers open during the game.
- Select a time control, side, and appearance.
- Play against Stockfish 18 Lite or review completed games with position evaluations and suggested continuations.
- Game history and appearance preferences are saved in the current browser.

## Deployment

The Publish Gambit workflow bundles Stockfish 18.0.0 Lite from npm into GitHub Pages. Configure the publishing source as GitHub Actions.

Stockfish is available under GPLv3. The deployed engine directory includes the license and a reference to its upstream source.

Friend rooms use PeerJS and WebRTC. Network connectivity varies, and rooms are intended for casual games.
