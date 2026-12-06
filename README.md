# F1 podium predictions

Before each race this season I predict the podium from the qualifying result and write about it on LinkedIn and Medium. This repo has one notebook per race, so you can see exactly how each prediction was made and check it against what happened.

All notebooks are copies of `notebooks/Race_Template.ipynb`. For a new race, copy the template, change only the settings cell at the top (date, circuit, session numbers, penalties from the official grid) and run all cells.

## Scorecard

| Race | Predicted podium | Actual podium | Right |
|---|---|---|---|
| Mexico City (1 Nov) | Russell, Verstappen, Hamilton | Verstappen, Hamilton, Antonelli | 2 of 3 |
| Brazil (8 Nov), first version | Russell, Norris, Verstappen | Norris, Verstappen, Hadjar | 2 of 3 |
| Brazil (8 Nov), corrected version | Russell, Norris, Leclerc | Norris, Verstappen, Hadjar | 1 of 3 |
| Las Vegas (22 Nov UTC) | Verstappen, Hadjar, Russell | Verstappen, Norris, Piastri | 1 of 3 |
| Qatar (29 Nov UTC) | Verstappen, Antonelli, Russell | Antonelli, Russell, Piastri | 2 of 3 |
| Abu Dhabi (6 Dec UTC) | Antonelli, Hadjar, Russell | Verstappen, Piastri, Antonelli | 1 of 3 |

Notes on the table:

- Mexico was re-run after the race with the final version of the code, using only data from before the race. The picks can differ from what I posted at the time.
- Brazil: the first version was committed on 7 Nov, before the race, but it used the raw qualifying order, which was wrong because it ignored the penalties (it had Verstappen 16th, he started 21st, and Russell, Leclerc, Hamilton and others had penalties too). I corrected the grid and re-ran it during the race, committed 8 Nov 17:43 UTC, so the corrected picks (Russell, Norris, Leclerc) are not a true pre-race prediction. The first version had Russell, Norris and Verstappen.
- The official grid had Verstappen 21st and Perez 22nd. I put Verstappen 22nd in the corrected run, so that was one slot off.
- Hadjar (5th on the real grid) was the surprise podium, the model gave him about 10%.
- The Mexico notebook was re-run with the same grid handling as Brazil. The picks did not change.
- Las Vegas: made after qualifying and before the race. I checked the grid against the official one this time (five penalties: Antonelli, Piastri, Sainz, Stroll, Bearman). The Mexico notebook uses the same grid code now and its picks did not change.
- Las Vegas result: Verstappen won, Norris 2nd, Piastri 3rd after starting 17th (10 place power unit penalty). Hadjar was running 3rd when his front wing broke on lap 26 and he finished 14th in the race-day reports and 15th (10 seconds later) in the final classification. I could not find the reason for the change. Russell hit the wall on lap 48 and finished 9th. "Top 3 on the grid" (Verstappen, Russell, Norris) would have got 2 of 3 here, so the model did worse than the simple rule this time. Piastri was only 3% in my model.
- Qatar: made after qualifying and before the race. The grid matches the official one. Only Perez has a penalty (5 places) and it changes nothing because he qualified last. An impeding investigation on Camara was still open when I ran it. Verstappen starts 6th and is still the top pick because of his recent form, but the model is only slightly ahead of the top 3 on the grid rule (2.16 against 2.04 of 3 on the tested races).
- Qatar result: Antonelli won, Russell 2nd, Piastri 3rd. Verstappen started 6th and finished 4th, about 1.2 seconds behind Piastri. Russell led early, then debris from a polystyrene block got stuck under his car after the lap 12 virtual safety car and he lost pace, so Antonelli passed him at the second stops. "Top 3 on the grid" (Russell, Antonelli, Norris) also got 2 of 3 here, so the model and the simple rule tied. Piastri was 27% in my model.
- Abu Dhabi: made after qualifying and before the race. The grid is the qualifying order, no grid penalties were on record. Piastri's Q1 incident got no further action. Bearman's unsafe release in Q2 was still under investigation when I ran it, and he starts 14th so it does not change the picks. The best model on the tested races was a decision tree on grid and form (2.15 of 3 against 2.04 for the top 3 on the grid rule). It gave Russell and Verstappen the same chance (50%), so I took the one with the better grid slot, Russell.
- Abu Dhabi result: Verstappen won from 4th, passing Piastri on lap 57 of 58. Antonelli was 3rd. Hadjar started on pole, lost the lead on the first lap, had aero damage and finished 8th. Norris crossed the line 4th but got a 5 second penalty after the race for leaving the track at turn 6 and keeping the place, which moves Russell to 4th and Norris to 5th. The podium did not change. "Top 3 on the grid" was the same three drivers as my picks, so it also got 1 of 3. Verstappen was the driver the model had tied with Russell, and I took Russell on the grid slot tie-break.
- I will keep the misses in the table.

## How it works

1. Download race results (Jolpica / Ergast, through fastf1) and weather and practice times (OpenF1).
2. Build inputs for every driver in every past race: starting position, average finish and points over the last 5 races, podium rate, the team's recent points, and the driver's recent finishes at the same circuit.
3. Test 7 scikit-learn models walking forward through every race since the start of 2025. For each race the model is trained on earlier races only, then predicts that race's podium. The score is how many of the 3 picked drivers really finished on the podium.
4. Keep the best model and use it on the new grid.

Models tested: logistic regression, decision tree, random forest, extra trees, gradient boosting, histogram gradient boosting and XGBoost. The comparison to beat is "the top 3 on the grid are the podium".

## What I found

For Brazil, over 43 races the best model gets 2.19 of 3 podium drivers right per race, and the grid rule gets 2.07. That is a small edge and I would not call it proven. The models mostly agree with the grid and then move a few drivers up or down based on recent form.

Things that did not help:

- practice pace (best lap gap to the fastest car in practice)
- how wet qualifying was
- air temperature in qualifying (I tried it for Las Vegas, which was cold at about 13 C, but only 3 cold sessions are in the data and the picks did not change, so it is not in the model)
- recent form without the grid (clearly worse)

Only a handful of past qualifying sessions were wet, so the rain input does not have much to learn from.

## Limitations

- Penalties are added by hand in the settings cell, from news and race control messages. Check them.
- The weather forecast for race day is not an input.
- The test set is about 43 races, so small differences between models are mostly luck.
- A driver who starts far back with strong recent form (Verstappen in Brazil) is where the models disagree most. In the 2023 to 2026 data, 5 of 23 such drivers reached the podium.

## Running it

```
pip install -r requirements.txt
```

Open `notebooks/Race_Template.ipynb` (or any race notebook) and run all cells. The first run takes a few minutes because it downloads about 90 race weekends from OpenF1, after that it reads from a local cache folder. OpenF1 blocks access while a session is running, so run it between sessions.

`make_card.py` draws the podium image from a predictions csv, for example:

```
python make_card.py predictions/brazil_2026.csv "Brazilian GP 2026" "Predicted podium after a wet qualifying" images/brazil_podium_card.png
```

## Data and credit

- Results: Jolpica (Ergast API) through [fastf1](https://github.com/theOehrly/Fast-F1)
- Weather and practice times: [OpenF1](https://openf1.org)
- Thanks to [Mariana Antaya](https://github.com/mar-antaya) for her F1 prediction project, which got me started on this.

This is a personal project and it is not affiliated with Formula 1.

## License

MIT, see [LICENSE](LICENSE).
