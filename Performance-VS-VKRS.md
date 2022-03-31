This is a fun one. Playing [Squabble](squabble.me) online has taught me one of the fan favorite strategies.

### Valid Key-Reduction Strategy (VKRS)
To maximize your ability to guess the word, turn it into a set most likely to contain all the necessary letters and reduce the real estate left on the keyboard. By using the following words:

```
W A L T Z
Q U I C K
G Y B E S
N Y M P H
F J O R D
```

you remove all but `V` and `X` from the keyboard, use each letter no more than once (excepting `Y`), and you basically turn wordle into a scramble. Great strategy for a person trying to solve quickly. 

## Hard Mode Subtractive Strategy (HMSS)

I wanted to see how this performed against HMSS, so I used the `board_builder` utility and launched a [HelloWordl](hellowordl.net) instance and plugged the same VKRS word set into both tools.

My intent was to determine how quickly the tool could identify better words to play
I copied the [HelloWordl instance](https://hellowordl.net/?challenge=bGFiZWw) for repeated use and tested VKRS against HMSS, since the best possible result for VKRS is 6 words to the result. 

|run|1|2|3|4|5|
|-|-|-|-|-|-|
|starter| ALONE | CREAM | ABOUT | SIRED | ARISE |
|num guesses| 5 | 5 | 4 | 5 | 4 |

Next, I tested VKRS against random wordles, and recorded the number of valid guesses at guess 6.

|run|1|2|3|4|5|
|-|-|-|-|-|-|
|successful| yes | yes | yes | yes | yes |
|final word| THUMB | MOUND | BEAST | LODGE | GODLY |
|remaining guesses| 1 | 1 | 2 | 1 | 1 |
|guessed at entry| 3 | 4 | 3 | 3 | 5 |
|HMSS solved in| 3 | 8 | 2 | 3 | 4 |
|ratio VKRS:HMSS|2|.75|3|2|1.5|
|link| [dGh1bWI](https://hellowordl.net/?challenge=dGh1bWI)| [bW91bmQ](https://hellowordl.net/?challenge=bW91bmQ) | [YmVhc3Q](https://hellowordl.net/?challenge=YmVhc3Q) | [bG9kZ2U](https://hellowordl.net/?challenge=bG9kZ2U) | [Z29kbHk](https://hellowordl.net/?challenge=Z29kbHk) |

Interestingly enough, only one VKRS solve had a green letter placed in 5 tries. This indicates that green letters are harder to come by with this approach, possibly because the effort to choose words which encapsulate the alphabet results in a set of words semantically very distant from common words. 

Also note that anagrams break this. Run three could have failed if I guessed the wrong one of two remaining valid choices. 

I also found that, with a hard mode strategy, guessing a common word substring early means that there are more options, and sometimes algorithm weighting may result in a failure by guessing the correct word last, as was the case with `MOUND`, which took 8 tries to get correct due to having a large valid pool (6 valid words) after identifying ` O U N D ` in guess two.

```
 S  I  R  E  D
 W  O  U  N  D
 F  O  U  N  D
 B  O  U  N  D
 P  O  U  N  D
 H  O  U  N  D
 L  O  U  N  D
 M  O  U  N  D
```

This indicated that a hybrid approach for a general purpose solver could prove useful. A large ratio of green letters to word length, along with a large word pool, could indicate that the best move is to find candidates that reduce the pool. For example, playing `PHLEM` after `WOUND` would have forced `MOUND` to be the only valid option and could have finished in 3 turns instead of 8.