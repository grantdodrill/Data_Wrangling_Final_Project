# NBA Moneyball: Maximizing Wins per Dollar
Grant Dodrill

## Introduction

One of the biggest challenges NBA general managers face is constructing
a competitive team without overspending on player salaries. To address
this challenge, teams adopt different roster construction strategies, to
build a roster they feel is best fit for success

Using NBA salary and performance data from the 2022–2023 season, I will
explore the relationship between player compensation and performance
before simulating these three roster construction strategies to
determine which is most effective.

## Measuring Player Performance

For this analysis, I will primarily use Win Shares (WS), a basketball
statistic that estimates a player’s contribution to their team’s wins
through both offensive and defensive performance. I will also calculate
Win Shares per million dollars of salary to identify which players
provide the greatest value relative to their contracts.

## Data Preparation

# Importing the Dataset

For this analysis, I will begin by importing and examining the dataset.
The dataset contains 467 NBA players and 52 variables from the 2022–2023
season, including player salaries, positions, playing time, and
individual performance statistics.

``` python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

##import dataset
nba = pd.read_csv("nba_2022-23_all_stats_with_salary.csv")

## Inspect data
nba.head()
nba.columns
nba.shape
```

    (467, 52)

## Cleaning and Subsetting the Data

After examining the dataset, there are several variables that are not
relevant to the research question. Therefore, it needs to be cleaned and
subsetted before it can be used for analysis. First, I will remove the
unnecessary index column and subset the dataset to focus on player
salary, playing time, positions, and performance statistics.

``` python
## unnamed: 0 column has no useful data, so will be dropped
nba = nba.drop(columns=['Unnamed: 0']) 

## subset for relevant variables
nba = nba.loc[:, ['Player Name', 'Salary', 'Position',
                  'Age', 'Team', 'GP', 'MP', 'PTS',
                  'AST', 'TRB', 'STL', 'BLK', 'PER',
                  'TS%', 'OWS', 'DWS', 'WS']]

nba.info() ## one missing player value for TS%
```

    <class 'pandas.DataFrame'>
    RangeIndex: 467 entries, 0 to 466
    Data columns (total 17 columns):
     #   Column       Non-Null Count  Dtype  
    ---  ------       --------------  -----  
     0   Player Name  467 non-null    str    
     1   Salary       467 non-null    int64  
     2   Position     467 non-null    str    
     3   Age          467 non-null    int64  
     4   Team         467 non-null    str    
     5   GP           467 non-null    int64  
     6   MP           467 non-null    float64
     7   PTS          467 non-null    float64
     8   AST          467 non-null    float64
     9   TRB          467 non-null    float64
     10  STL          467 non-null    float64
     11  BLK          467 non-null    float64
     12  PER          467 non-null    float64
     13  TS%          466 non-null    float64
     14  OWS          467 non-null    float64
     15  DWS          467 non-null    float64
     16  WS           467 non-null    float64
    dtypes: float64(11), int64(3), str(3)
    memory usage: 70.5 KB

In the NBA, many players can play multiple positions. In order to build
a starting 5 lineup, it makes sense to reclassify players with multiple
listed positions to their primary position group.

``` python
nba['Position'].value_counts() 
nba.loc[nba['Position'].str.contains('-')]

nba['Position'] = nba['Position'].str.replace('PG-SG', 'PG')
nba['Position'] = nba['Position'].str.replace('SF-SG', 'SF')
nba['Position'] = nba['Position'].str.replace('SG-PG', 'SG')
nba['Position'] = nba['Position'].str.replace('SF-PF', 'SF')

nba['Position'].value_counts()
```

    Position
    SG    117
    SF     94
    C      91
    PF     86
    PG     79
    Name: count, dtype: int64

After assigning each player with their primary positions, all players
are classified as either: point guard (PG), shooting guard (SG), small
forward (SF), power forward (PF), and center (C).

# Establishing Player Eligibility

In order to build a competitive starting five, it makes sense to focus
on players who receive consistent playing time throughout the season.
Players who have limited games play or minutes per game may distort
performance and cost-efficiency comparisons.

To mitigage this, only players who played in at least 40 games, and
averaged at least 20 minutes per game will be used for our analysis

``` python
nba = nba.query('MP >= 20 and GP >= 40')
```

After applying these requirements, the dataset has been reduced from 467
players to 195 players. These players will serve as our eligible player
pool throughout the remainder of the analysis.

## Creating Player Valuation Variables

In order to evauluate player produdution relative to compensation, there
are new variables that are needed. To create these variables, I convered
salaries into millions of dollars to make analysis easier to interpret.
Then using our dataset, a players season totals for points, assists and
rebounds are estimated by multiplying their game avergage by games
played. Finally, these season totals, are then divided by their salary
in order to determine their production generated per million of dollars
spent on their contract.

``` python
nba['Salary_M'] = nba['Salary'] / 1000000 

## total production variables
nba['Total_Points'] = nba['PTS'] * nba['GP']
nba['Total_Assists'] = nba['AST'] * nba['GP']
nba['Total_Rebounds'] = nba['TRB'] * nba['GP']

## performance per contract million 
nba['Points_Value'] = nba['Total_Points'] / nba['Salary_M']
nba['Assists_Value'] = nba['Total_Assists'] / nba['Salary_M']
nba['Rebounds_Value'] = nba['Total_Rebounds'] / nba['Salary_M']
nba['WS_Value'] = nba['WS'] / nba['Salary_M']
```

The primary valuation metric used throughout this analysis will be
WS_Value, which represents the number of Win Shares a player generates
per million dollars of salary. This variable will provide the ability to
distinguish between players who provide the greatest overall
contributions to winning and players who provide the greatest value
relative to their contracts.

## Q1: Which positions are players paid the most on average

Before determining how to allocate a starting five budget, it is
important to understand how player salaries vary across positions. If
certain positions are significantly more expensive than others,
distributing the budget evenly across all five positions may not be the
most effective strategy.

``` python
position_salary = nba.groupby('Position')['Salary_M'].mean()
position_salary

position_salary = position_salary.reset_index()

sns.barplot(data=position_salary,
            x='Position',
            y='Salary_M')

plt.title('Average NBA Salary by Position')
plt.ylabel('Average Salary (Millions)')
plt.show()
```

![](readme_files/figure-commonmark/cell-7-output-1.png)

To understand which positions are paid most on average, I used groupby()
to group players by position and calculated the average salary for each
positional group. Then, I then created a bar chart to visualize the
differences in compensation.

The results show that point guards earn the highest average salary at
approximately \$20.28 million, followed by centers at \$16.12 million.
Shooting guards earn the lowest average salary at approximately \$11.86
million.

## Q2: Do higher salary players translate to more wins?

To understand if higher salaries mean more wins, I examine the
relationship between player salaries and Win Shares to determine whether
higher-paid players generally provide greater contributions to winning.
I chose a scatterplot with a regression line to visualize the direction
of this relationship and identify potential differences in performance
among players earning similar salaries.

``` python
sns.regplot(data=nba,
            x='Salary_M',
            y='WS',
            scatter=True,
            line_kws={'color': 'C0'},
            ci=None)
plt.title('Relationship Between Salary and Win Shares')
plt.xlabel('Salary (Millions)')
plt.ylabel('Win Shares')
plt.show()
```

![](readme_files/figure-commonmark/cell-8-output-1.png)

The visualization shows a positive relationship between player salaries
and Win Shares, suggesting that higher-paid players generally contribute
more to winning. However, there is considerable variation around the
regression line, with several lower-paid players generating more Win
Shares than significantly higher-paid players.

To look into this further, I will use quantiles to compare the average
salaries, Win Shares, and Win Shares per million dollars of players in
the top 25% and bottom 25% of salaries.

``` python
## Win Shares by higher / lower players propprtionally to salary
high_salary = nba.loc[
    nba['Salary_M'] >= nba['Salary_M'].quantile(.75)]

low_salary = nba.loc[
    nba['Salary_M'] <= nba['Salary_M'].quantile(.25)]

high_salary[['Salary_M', 'WS', 'WS_Value']].mean().round(2) ## Win Share based on per contract million

low_salary[['Salary_M', 'WS', 'WS_Value']].mean().round(2) ## Win Share based on million
```

    Salary_M    2.97
    WS          3.45
    WS_Value    1.32
    dtype: float64

The results show that players in the top 25% of salaries earn an average
of \$33.58 million and generate 6.28 Win Shares, while players in the
bottom 25% earn an average of \$2.97 million and generate 3.45 Win
Shares.

The highest-paid players earn approximately 11.3 times as much as the
lowest-paid players but generate only 1.82 times as many Win Shares.
Additionally, players in the bottom 25% generate approximately 6.9 times
as many Win Shares per million dollars of salary on average.

These findings suggest that although higher salaries are generally
associated with greater contributions to winning, player performance
does not increase proportionally with salary.

## Q3: When are there diminishing returns on salary?

After understanding that higher-paid players do not necessarily provide
proportionally greater contributions to winning. I was curious to
understand where on average there are diminishing returns on salary, to
do this I divide players into five salary groups and compare their
average salaries, points, rebounds, assists, Win Shares, and Win Shares
per million dollars.

This will allow me to examine how player performance and cost efficiency
change as salaries increase.

``` python
##Breaking up players by salary groups
nba.loc[nba['Salary_M'] < 5, 'Salary_Group'] = 'Under $5M'

nba.loc[(nba['Salary_M'] >= 5) &
        (nba['Salary_M'] < 15), 'Salary_Group'] = '$5M-$15M'

nba.loc[(nba['Salary_M'] >= 15) &
        (nba['Salary_M'] < 25), 'Salary_Group'] = '$15M-$25M'

nba.loc[(nba['Salary_M'] >= 25) &
        (nba['Salary_M'] < 35), 'Salary_Group'] = '$25M-$35M'

nba.loc[nba['Salary_M'] >= 35, 'Salary_Group'] = '$35M+'

## Avg stats at each salary level
salary_summary = nba.groupby('Salary_Group').agg(
    {'Salary_M': 'mean',
     'PTS': 'mean',
     'TRB': 'mean',
     'AST': 'mean',
     'WS': 'mean',
     'WS_Value': 'mean'}
).sort_values('Salary_M').round(2)

salary_summary
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|              | Salary_M | PTS   | TRB  | AST  | WS   | WS_Value |
|--------------|----------|-------|------|------|------|----------|
| Salary_Group |          |       |      |      |      |          |
| Under \$5M   | 2.76     | 10.93 | 4.26 | 2.45 | 3.47 | 1.39     |
| \$5M-\$15M   | 9.19     | 12.25 | 4.53 | 2.83 | 3.39 | 0.39     |
| \$15M-\$25M  | 19.02    | 15.06 | 5.22 | 3.40 | 5.07 | 0.27     |
| \$25M-\$35M  | 30.48    | 20.83 | 5.72 | 5.30 | 6.55 | 0.22     |
| \$35M+       | 40.41    | 23.17 | 6.70 | 5.01 | 6.48 | 0.16     |

</div>

To create this summary, I used conditional subsetting to assign each
player to a salary group. I then used groupby() and agg() to calculate
the average performance statistics for each group and sorted the results
by average salary.

``` python
##Visualzation of wins per group
sns.barplot(data=salary_summary,
            x='Salary_Group',
            y='WS')
plt.title('Average Win Shares by Salary Group')
plt.show()
```

![](readme_files/figure-commonmark/cell-11-output-1.png)

Players earning between \$25 million and \$35 million generate the
highest average Win Shares at 6.55, compared to 6.48 for players earning
\$35 million or more. Additionally, players earning less than \$5
million generate slightly more average Win Shares than players earning
between \$5 million and \$15 million. These findings suggest that
increasing player salaries does not always result in greater
contributions to winning.

``` python
sns.barplot(data=salary_summary,
            x='Salary_Group',
            y='WS_Value')
plt.title('Win Shares per Million Dollars by Salary Group')
plt.show()
```

![](readme_files/figure-commonmark/cell-12-output-1.png)

Results show that average Win Shares per million dollars consistently
decrease as player salaries increase. Players earning less than \$5
million generate an average of 1.39 Win Shares per million dollars,
while players earning \$35 million or more generate only 0.16.

This suggests that NBA teams may experience diminishing returns when
investing in increasingly expensive players. Identifying productive
players on inexpensive contracts could therefore allow teams to allocate
additional financial resources toward other positions.

## Q4: Which positions have most value

``` python
position_value = nba.groupby('Position').agg(
    {'Salary_M': 'mean',
     'WS': 'mean',
     'WS_Value': 'mean'}
)
position_value

sns.barplot(data=position_value.reset_index(),
            x='Position',
            y='WS_Value')

plt.title('Average Player Value by Position')
plt.ylabel('Win Shares per Million Dollars')
plt.show()
```

![](readme_files/figure-commonmark/cell-13-output-1.png)

The results show that centers provide the greatest average Win Shares
per million dollars at approximately 0.74, followed by shooting guards
at 0.62. Despite earning the highest average salaries, point guards
provide the lowest average value at approximately 0.42 Win Shares per
million dollars.

These findings suggest that the most expensive positions are not
necessarily the most cost-efficient. Understanding these differences may
help NBA general managers identify opportunities to allocate their
financial resources more effectively.

## Q5: Who are most undervalued players?

After identifing which salary groups and positions provide the greatest
value, I will examine individual players to identify those who provide
the greatest contributions to winning relative to their contracts.

I will begin by using idxmax() to identify the player with the highest
WS_Value in the dataset.

``` python
nba.loc[nba['WS_Value'].idxmax()]
```

    Player Name       Austin Reaves
    Salary                  1563518
    Position                     SG
    Age                          24
    Team                        LAL
    GP                           64
    MP                         28.8
    PTS                        13.0
    AST                         3.4
    TRB                         3.0
    STL                         0.5
    BLK                         0.3
    PER                        14.9
    TS%                       0.687
    OWS                         4.1
    DWS                         1.4
    WS                          5.4
    Salary_M               1.563518
    Total_Points              832.0
    Total_Assists             217.6
    Total_Rebounds            192.0
    Points_Value         532.133305
    Assists_Value        139.173326
    Rebounds_Value       122.799993
    WS_Value                3.45375
    Salary_Group          Under $5M
    Name: 370, dtype: object

Austin Reaves was the most cost-efficient eligible player during the
2022–2023 NBA season. His relatively inexpensive contract, combined with
his contributions to winning, made him an exceptional value.

In order to understand the most cost-efficient player at each position,
I use a for loop to automate the process. During each iteration, I will
subset the dataset by position, identify the player with the highest
WS_Value using idxmax(), and store the selected player’s information. I
will then use concat() to combine the five selected players into a
single DataFrame

``` python
positions = ['PG', 'SG', 'SF', 'PF', 'C'] #list of positions, to find best value at position

best_players = [None] * len(positions) # list to store players

for i in range(len(positions)):
    position_data = nba.loc[nba['Position'] == positions[i]] ##filter by position
    best_players[i] = position_data.loc[
        [position_data['WS_Value'].idxmax()]
    ]

best_value_team = pd.concat(best_players, ignore_index=True)

best_value_team.loc[:, ['Player Name', 'Position',
                        'Salary_M', 'WS', 'WS_Value']]
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|     | Player Name      | Position | Salary_M | WS  | WS_Value |
|-----|------------------|----------|----------|-----|----------|
| 0   | Tre Jones        | PG       | 1.782621 | 3.4 | 1.907304 |
| 1   | Austin Reaves    | SG       | 1.563518 | 5.4 | 3.453750 |
| 2   | Jaden McDaniels  | SF       | 2.161440 | 4.4 | 2.035680 |
| 3   | Kenrich Williams | PF       | 2.000000 | 3.3 | 1.650000 |
| 4   | Daniel Gafford   | C        | 1.930681 | 6.1 | 3.159507 |

</div>

The resulting starting five consists of the most cost-efficient eligible
player at each position. However, although this team provides
exceptional value relative to its total salary, it does not necessarily
represent the most competitive starting five.

When constructing a roster, the objective is not simply to minimize
spending, but to maximize performance within the available budget. With
that in mind, I will now shift the analysis toward maximizing total Win
Shares rather than Win Shares per million dollars.

## Q6: What is the best roster building strategy?

With NBA budgets, GM’s need to keep budgets in mind. In this simulation,
there is a budget of \$100M to build out the most competitive starting 5
lineup. To determine how we can effectively balance these
considerations, I will simulate three different roster construction
strategies.

Superstar Strategy: Allocate a significant portion of the budget toward
one superstar at the small forward position, while surrounding them with
less expensive supporting players.

Balanced Strategy: Allocate the budget evenly across all five positions,
allowing up to \$20 million to be spent on each player.

Big Three Strategy: Allocate a significant portion of the budget toward
three players at the point guard, small forward, and center positions,
while surrounding them with two inexpensive supporting players.

``` python
budgets = pd.DataFrame({
    'Position': ['PG', 'SG', 'SF', 'PF', 'C'],
    'Superstar': [10, 10, 45, 15, 20],
    'Balanced': [20, 20, 20, 20, 20],
    'Big Three': [30, 5, 30, 5, 30]
})
budgets

# merge dataframes so each player now has a corresponding maximum salary 
#for each of the three strategies, based on  position
nba_budget = pd.merge(
    nba,
    budgets,
    on='Position',
    how='inner'
)
nba_budget
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | Player Name | Salary | Position | Age | Team | GP | MP | PTS | AST | TRB | ... | Total_Assists | Total_Rebounds | Points_Value | Assists_Value | Rebounds_Value | WS_Value | Salary_Group | Superstar | Balanced | Big Three |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | Stephen Curry | 48070014 | PG | 34 | GSW | 56 | 34.7 | 29.4 | 6.3 | 6.1 | ... | 352.8 | 341.6 | 34.250042 | 7.339295 | 7.106301 | 0.162263 | \$35M+ | 10 | 20 | 30 |
| 1 | Russell Westbrook | 47080179 | PG | 34 | LAL/LAC | 73 | 29.1 | 15.9 | 7.5 | 5.8 | ... | 547.5 | 423.4 | 24.653687 | 11.629098 | 8.993169 | 0.040357 | \$35M+ | 10 | 20 | 30 |
| 2 | LeBron James | 44474988 | PF | 38 | LAL | 55 | 35.5 | 28.9 | 6.8 | 8.3 | ... | 374.0 | 456.5 | 35.739189 | 8.409221 | 10.264196 | 0.125913 | \$35M+ | 15 | 20 | 5 |
| 3 | Kevin Durant | 44119845 | PF | 34 | BRK/PHO | 47 | 35.6 | 29.1 | 5.0 | 6.7 | ... | 235.0 | 314.9 | 30.999656 | 5.326401 | 7.137378 | 0.154126 | \$35M+ | 15 | 20 | 5 |
| 4 | Bradley Beal | 43279250 | SG | 29 | WAS | 50 | 33.5 | 23.2 | 5.4 | 3.9 | ... | 270.0 | 195.0 | 26.802683 | 6.238555 | 4.505623 | 0.078560 | \$35M+ | 10 | 20 | 5 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 190 | Tre Jones | 1782621 | PG | 23 | SAS | 68 | 29.2 | 12.9 | 6.6 | 3.6 | ... | 448.8 | 244.8 | 492.084408 | 251.764116 | 137.325881 | 1.907304 | Under \$5M | 10 | 20 | 30 |
| 191 | Ayo Dosunmu | 1563518 | SG | 23 | CHI | 80 | 26.2 | 8.6 | 2.6 | 2.8 | ... | 208.0 | 224.0 | 440.033309 | 133.033326 | 143.266659 | 1.854792 | Under \$5M | 10 | 20 | 5 |
| 192 | Isaiah Livers | 1563518 | PF | 24 | DET | 52 | 23.1 | 6.7 | 0.8 | 2.8 | ... | 41.6 | 145.6 | 222.830821 | 26.606665 | 93.123328 | 0.639583 | Under \$5M | 15 | 20 | 5 |
| 193 | Austin Reaves | 1563518 | SG | 24 | LAL | 64 | 28.8 | 13.0 | 3.4 | 3.0 | ... | 217.6 | 192.0 | 532.133305 | 139.173326 | 122.799993 | 3.453750 | Under \$5M | 10 | 20 | 5 |
| 194 | Jose Alvarado | 1563518 | PG | 24 | NOP | 61 | 21.5 | 9.0 | 3.0 | 2.3 | ... | 183.0 | 140.3 | 351.131231 | 117.043744 | 89.733537 | 1.151250 | Under \$5M | 10 | 20 | 30 |

<p>195 rows × 29 columns</p>
</div>

The budget DataFrame establishes the maximum salary permitted at each
position under the three roster strategies. By merging this DataFrame
with the NBA dataset using Position as the common variable, each player
is assigned a corresponding salary limit under each strategy.

# Constructing the Starting Fives

To automate roster construction, I will use nested for loops. The outer
loop will iterate through the three roster strategies and filter players
based on their positional budgets. The inner loop will then select the
eligible player with the highest Win Shares at each position.

``` python
## filter out where players exceed budget, then use nested for loop to build out different rosters
strategies = ['Superstar', 'Balanced', 'Big Three'] #roster strategies

all_teams = [None] * len(strategies)

#filter by roster strategy/ position budget under strategy
for i in range(len(strategies)):
    strategy = strategies[i]
    eligible_players = nba_budget.loc[nba_budget['Salary_M'] <= nba_budget[strategy]]
    selected_players = [None] * len(positions)

    for j in range(len(positions)):
        position_data = eligible_players.loc[eligible_players['Position'] == positions[j]] #filter for players at position
        selected_players[j] = position_data.loc[[position_data['WS'].idxmax()]] #most ws per player

    team = pd.concat(selected_players, ignore_index=True)

    team['Strategy'] = strategy

    all_teams[i] = team

simulation_results = pd.concat(
    all_teams,
    ignore_index=True
)

## different starting 5 teams based on roster strategy w/ salary and win share
simulation_results.loc[:, ['Strategy', 'Position',
                            'Player Name', 'Salary_M', 'WS']]

simulation_results.pivot(
    index='Position',
    columns='Strategy',
    values='Player Name'
).loc[['PG', 'SG', 'SF', 'PF', 'C'],
      ['Superstar', 'Balanced', 'Big Three']]
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

| Strategy | Superstar         | Balanced       | Big Three         |
|----------|-------------------|----------------|-------------------|
| Position |                   |                |                   |
| PG       | Darius Garland    | Darius Garland | Jalen Brunson     |
| SG       | Immanuel Quickley | Derrick White  | Immanuel Quickley |
| SF       | Jayson Tatum      | Josh Hart      | DeMar DeRozan     |
| PF       | Evan Mobley       | Evan Mobley    | Jarred Vanderbilt |
| C        | Jarrett Allen     | Jarrett Allen  | Domantas Sabonis  |

</div>

After constructing three starting fives and used concat() to combine the
results into a single DataFrame. I then used pivot() to compare the
starting lineups side by side. Several players were selected under
multiple strategies, highlighting their ability to provide strong
statistical production within different budget constraints.

# Evaluating the Roster Strategies

To determine which strategy is most effective, I will compare the
combined salaries, points, rebounds, assists, Win Shares, and Win Shares
per million dollars of each starting five.

``` python
team_results = simulation_results.groupby('Strategy').agg(
    {'Salary_M': 'sum',
     'PTS': 'sum',
     'TRB': 'sum',
     'AST': 'sum',
     'WS': 'sum'}
).reset_index()

team_results['WS_Value'] = (
    team_results['WS'] / team_results['Salary_M']
)
team_results

##Team performancd viz
sns.barplot(data=team_results,
            x='Strategy',
            y='WS')

plt.title('Total Win Shares by Roster Strategy')
plt.show()

##salary costs by strategy
sns.barplot(data=team_results,
            x='Strategy',
            y='Salary_M')

plt.title('Total Salary by Roster Strategy')
plt.ylabel('Salary ($ Millions)')
plt.show()
```

![](readme_files/figure-commonmark/cell-18-output-1.png)

![](readme_files/figure-commonmark/cell-18-output-2.png)

The results show that the Superstar strategy generates the highest
combined Win Shares at 42.8, followed by the Big Three strategy at 41.7
and the Balanced strategy at 39.0.

The Superstar strategy outperforms the Big Three strategy while spending
approximately \$12.75 million less. Additionally, none of the three
strategies required the entire \$100 million budget.

Finally, I will use idxmax() to identify the roster strategy that
generates the highest combined Win Shares.

``` python
team_results.loc[team_results['WS'].idxmax()]
```

    Strategy    Superstar
    Salary_M    70.067534
    PTS              97.1
    TRB              34.5
    AST              20.3
    WS               42.8
    WS_Value     0.610839
    Name: 2, dtype: object

The Superstar strategy proved to be the most effective of the three
approaches, generating the highest combined Win Shares and the greatest
overall Win Shares per million dollars. By surrounding Jayson Tatum with
productive players on relatively inexpensive contracts, this strategy
generated 42.8 Win Shares while spending only \$70.07 million of the
available \$100 million budget.

## Conclusion

Throughout this project, I examined the relationship between NBA player
salaries, individual performance, and roster construction strategies.
The analysis showed that while higher-paid players generally generate
more Win Shares, their performance does not increase proportionally with
their compensation.

After simulating three roster construction strategies, I found that the
Superstar strategy provided the greatest statistical production and cost
efficiency. These findings suggest that combining superstar talent with
productive players on inexpensive contracts may be an effective approach
to NBA roster construction.
