Welcome to the Cryptocurrency wiki!

1st Step: Change All Name & ticker symbol, Thus you able to use as new coin.
N.B. In terms of RimeCoin development Ignore This step.

2nd Step: change All Image . Thus able to change GUI interface.
3rd Step: Change Algorithom. (If need to change Algorithom. Here default is QuarkHash)
4th Step: Change src/chainparams.cpp File. Need major 5 place edit.
          1st: Line 57. You can add any block information. It's a security check for the coin.
          2nd: Line 94 to 97 . Change Message Value. Thus your peer message works perfect
          3rd: Line 136 to 141 . Change your all nework address.
          4th: Line 116. Change Text. Use any message
          5th: Line 133 AND 134 for Genesis hash.
5th Step: Change src/main.cpp . Need define reward scema. Line : 1624 to 1632 .
6th Step: Now You can build using build manual
