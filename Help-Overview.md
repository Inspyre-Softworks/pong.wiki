usage: **python3** __main__. **~p1**=\<P1 NAME\> **~p1c**=\<COLOR NAME OR HEX STRING\> **~p2**=\<P2 NAME\> **~p2c**=\<COLOR NAME OR HEX STRING\>

Pong (by [Inspyre Softworks](https://softworks.inspyre.tech)) is just as it seems; our version of the Atari hit;
Pong

optional arguments:
  ~h, ~~help            show this help message and exit
  ~p1 P1, ~~player1-name P1
                        Specify a name for player one from the command-line.
                        One white-space is allowed in this argument
  ~p1c P1_PADDLE_COLOR, ~~player1-paddle-color P1_PADDLE_COLOR
                        Designate the color you'd like the Player One paddle
                        to be
  ~p2 P2, ~~player2-name P2
                        Specify a name for player two from the command-line.
                        One white-space is allowed in this argument
  ~p2c P2_PADDLE_COLOR, ~~player2-paddle-color P2_PADDLE_COLOR
                        Designate the color you'd like the Player Two paddle
                        to be
  +v, ~~verbose         Program will output all information that it finds
                        might be useful to the end-user(s)
  +D, ~~debug           Program will output all logs. (This data is
                        essentially useless to non-developers or non-curious)
  +q, ~~quiet           Program will supress all logs that are not of level
                        WARNING and above.
