## Statistical visualization

- Buğra Fırat 2016, [A Visual Look at 2 Million Chess Games](https://blog.ebemunk.com/a-visual-look-at-2-million-chess-games), GitHub [@ebemunk](https://github.com/ebemunk)
    - ***Visualize the opening tree*** (very informative!)
    - White wins more often than Black, 39% to 30%, the rest being draws
    - Black was more likely to castle queenside, but White was more likely to not castle at all!
    - Average game length looks like a normal distribution with a mean somewhere around 70-ply (35 moves)
    - Average Material Difference per Ply fluctuates between +/- 0.50
    - *Heatmaps* for individual pieces are most interesting
        - Square Utilization: the squares that a piece moves to
        - Move Squares: squares that a piece moved from
        - Capture Squares: squares where a capture occurred
        - Checking Squares: squares where the move resulted in a check
    - Source code: [parse PGN files and extract statistics](https://github.com/ebemunk/pgnstats), d3.js [chess-dataviz](https://github.com/ebemunk/chess-dataviz)


## Artificial Intelligence

- AlphaZero vs. Stockfish 2017, [Self-play Reinforcement Learning masters Chess](https://compute.quora.com/Self-play-Reinforcement-Learning-masters-Chess)
    - Superb YouTube commentaries by [Jerry, aka ChessNetwork](https://www.youtube.com/watch?v=0g9SlVdv1PY&list=PLQsLDm9Rq9bEvlHwbsWlt5sta3M2t0aGe)
    - Stockfish open source development: https://github.com/official-stockfish/Stockfish

## Net resources

- [Lichess.org REST API](https://github.com/ornicar/lila#http-api) use curl to retrieve info by https URL.

## Books

- Karsten Müller, *Fundamental Chess Endgames*, excellent if you find Dvoretsky to be too heavy (Magnus Carlsen uses it in his studies). 


---

Shortcut to his page: https://git.io/chessref | Last update : 2017-12-28
