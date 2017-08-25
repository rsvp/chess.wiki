# perft

Game tree size is defined as the total number of games
that can be played from the initial position.
This number is also equal to the number of leaf nodes in a game tree.
The partial game tree size computed from any position and up
to a certain *depth* **d** is informally known as **perft(d)**.
In the area of computer chess programming,
perft is used to verify correct implementation of move generation
and to some extent for comparing efficiency.

Introductory reference: https://chessprogramming.wikispaces.com/Perft


## Some results

- perft(1) = 20
	
- perft(13) = 1,981,066,775,000,396,239 (approx 2\*10^18)

See https://chessprogramming.wikispaces.com/Perft+Results for details.



## Monte Carlo estimation

Daniel S. [Abdi 2013], *Monte carlo methods for estimating game tree size*.
(Wish there was a table of actual peft vs. MC estimate for chess.)

In 2013, Peter Österlund, who is the lead developer on the Droidfish app, gave a
good [estimate](http://talkchess.com/forum/viewtopic.php?topic_view=threads&p=514810&t=47740)
for perft(15):

```
mean  : 2.0150985437710440e+21
stddev: 0.0000017422002093e+21
``` 
> This corresponds to approximately 1.34e12 random walks.

For an estimator, that's still a lot of computing!
What is the best statistical fit between the exponent n (e.g. 21) and depth d (e.g. 15)
to obtain a rough expression for perft(n) in terms of d?


---

Revision date : 2017-08-25

[Abdi 2013]: https://027cfdf8-a-62cb3a1a-s-sites.googlegroups.com/site/dshawul/perft.pdf?attachauth=ANoY7cp88SwJzFJ4zasjad22vZvxe0vAFSMaNvQa67aDErtLhoKG0TXKtygM9UOXuDLcVzqEkXdwuqo4Ic8whVeRn3lqKmpS5TyKJHp4J1YCu_7v-WHJ4OXSgZtFF_ztzY2P78r4KYNQMIHffkHHQJhp0fH1IGQiQSnas24Bg_cre_04PSVhOlRa5bNCug8BtcUoAI8X1XGh&attredirects=0


