# bowling-game
anyone can see my project
# test_tc02.py
from bowling_game_original import BowlingGame

def test_tc02_all_spares():
    g = BowlingGame()
    # Roll 21 times: 10 frames * 2 rolls (5 + 5 each) + 1 bonus roll (5)
    for _ in range(21):
        g.roll(5)
    assert g.score() == 150
