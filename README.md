# Wordle Bot

My attempt at a wordle solver. Utilizes information theory to score the best next word based on
the expected information gained from them and reports when a 100% probability winning word is found.

At the time of writing,
https://wordly.org/ is where I primarily test this bot as it allows you to play as many times in a day as you want

# Usage

The project is built on Rust, so go install that if you want to try this out
For interactive mode, run

```
cargo r -r -- run
```


Example video showcasing how to use it:
https://cdn.discordapp.com/attachments/1393619010204995696/1400471298747928706/output.mp4?ex=688cc209&is=688b7089&hm=3ce6a428fb9a6750734a0be63aba4d76a60df0e30535574e428e0afe3bd718ee&

## Best Starting Words

The best words change depending on the word dictionary used.
As time goes by, as wordle's real dictionary continuously gets updated,
this list will drift further and further out of date.
So take this list with a "true at the time it was last calculated in (the git commit updating this list)"

```
1. 5.99997911881677 tares
2. 5.955513650736442 lares
3. 5.928704811072197 rales
4. 5.927630855392371 rates
5. 5.922237196485128 soare
6. 5.912167213741677 reais
7. 5.912140477637522 ranes
8. 5.905891356117929 nares
9. 5.890748316189877 teras
10. 5.868743962876187 tears
11. 5.856501219115474 arles
12. 5.854827528345939 sater
13. 5.852923949146397 raise
14. 5.851250937492645 tales
15. 5.842436513344611 saner
16. 5.8401900846565855 reals
17. 5.839011862408041 saine
18. 5.8387519697521 aeros
19. 5.838213943781008 salet
20. 5.829910331958268 seria
21. 5.828593189999868 tarse
22. 5.828199017888481 tores
23. 5.824644452529489 lears
24. 5.821444614401763 reans
25. 5.811306206295846 serai
```
