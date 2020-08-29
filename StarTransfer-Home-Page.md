The purpose of this experiment was to compare traditional eye-tracking and category learning behaviour to physical movement as recorded in a virtual environment. There were three conditions to the experiment 3D, eye-tracking and VR. 

## Manuscript

No Manuscript Yet

[StarTransfer Abstract Buffet](https://vault.sfu.ca/index.php/apps/files/?dir=%2FCogSciLab%2FStarTransfer%2FLit%20Cited)

## Project assets  

[StarTransfer GitHub Repo](https://github.com/SFU-Cognitive-Science-Lab/InProgress/tree/master/Starcraft/StarTransfer)

SFU Vault - https://vault.sfu.ca/index.php/apps/files/?dir=%2FCogSciLab%2FStarTransfer

Asana - https://app.asana.com/0/1189373488236169/list

GOTCHAS:
Gameid is not indicative of date. You need to order by date and time or any_xp to get a sense of time.

Important files: 
Flow_Of_Processing.key (a keynote file describing the database structure and its history)

Relevant tables (bfl database):
1. ***bfl_gamelevel - Contains game information (one row per game) + following variables
> * Medianfal (verified as accurate but perhaps incomplete)
> * ***SC2ReaderGameLevelVerification_passed - !!!Only analyze data that gets a 1 on this column!!! (duplicate-check; check-filexists; ensure consistency between gamelevel and whoisfiles/playerlevel; game-not-found check; only include survey players; include 1 survey response duplicates; check that game date was consistent with version; duplicate game check; check unique playersid/gameid; ensure that surveyplayer is in each game) - see Sc2ReaderGameLevelVerification.m for details.
> * Counts_In_DV - Probably should be 0 for StarTrans (to pass you need to pass the sc2readergamelevelverification, be 1v1, automm, competitive, faster, and have exactly 2 clients) See GameIDDropper.M for details.
> * is_meaningful -- Sc2ReaderGameLevelVerification_passed & non null on bfl_master. See Restrict_MasterTable_noNA.m for details.
> * Any_XP -- number of games a person has played prior to this game
? * N_TWOvTWOXP -- number of games played that are not 1v1 or 2v2.

2. ***bfl_master - a typical master table but be careful as this may contain duplicate games (use the is_meaningful column on bfl_gamelevel to be sure).

3. ***Bfl_master_dissfinal - One row per DOMINANT RACE game. All columns are meaningful. Only uses games that are in the dominant race analysis from dissertation.

4. bfl_races_dates_fal_medians - a table containing medianfal for a great number of games. Inclusion criteria are UNKNOWN. Use this over bfl_fal_medians.

5. bflmmr_nodupe - a table with mmr data and without duplications

Relevant tables (bfl_parsing database):

1. player_0 - raw replay data for player 0

2. player_0_pacs - aggregate data for each pac from player 0