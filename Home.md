Welcome to the Cricket-Outcome-Predictor wiki!
# For Win Probability Prediction:
1. Collect match information and deliveries csv files data.
2. Preprocess match info csv files which contain individual match information. Firstly, transform rows into column and keep desired parameters. These are:
* match_id
* city
* toss_winner
* toss_decision
* player_of_match
* winner	
3. Merge all processed match info and convert into single csv file.
4. Concatenate match_info.csv with deliveries.csv file.
5. Generate novel features from existing dataset. These are:
* target
* legal_ball
* runs_left
* balls_left
* wickets_left
* current_run_rate
* required_run_rate
* team_strength
6. Clean noisy data such as matches those were affected by rain.
7. Transform categorical data into numeric by one hot encoding.
8. Split data for train-test into 80-20 ratio.