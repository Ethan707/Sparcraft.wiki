## Current Arguments

Argument table:

|        Command         |       Default Value        |           Optional Value           |                     Description                      |
| :--------------------: | :------------------------: | :--------------------------------: | :--------------------------------------------------: |
|       `-search`        |       BottomUpSearch       | SimulatedAnnealing, BottomUpSearch |                   Search Algorithm                   |
|        `-bound`        |             20             |               &#160;               |              Bound for Bottom-Up Search              |
|          `-e`          | EvalProgramDefeatsStrategy |               &#160;               |                 Evaluation function                  |
|          `-n`          |             10             |               &#160;               |      Number of games played in each evaluation       |
|        `-time`         |            120             |               &#160;               |                Time limit in seconds                 |
|     `-temperature`     |            100             |               &#160;               |              SA\'s initial temperature               |
|        `-alpha`        |            0.6             |               &#160;               |                  SA\'s alpha value                   |
|        `-beta`         |            100             |               &#160;               |                   SA\'s beta value                   |
|      `-log_file`       |           &#160;           |               &#160;               |         File in which results will be saved          |
|    `-program_file`     |           &#160;           |               &#160;               |         File in which programs will be saved         |
| `--detect-equivalence` |           False            | True(But we didn't implement this) | Detect observational equivalence in Bottom-Up Search |
|    `--triage_eval`     |           False            |                True                |     Use a 3-layer triage for evaluating programs     |
|    `--triage_valid`    |           False            |                True                |       Use a 3-layer triage for validation set        |

## Add/Delete/Modify Arguments

the definitions of arguments are in the main.py

**Please modify this page as soon as possible if you add/delete/modify arguments**
