To get a better understanding of how both the tournament length and its predictability are influenced by the scheduling strategy, the 2013 PowerTAC tournament has been analyzed. The results have been used to develop a simulator that calculates the tournament length for different scheduling strategies. 

First is described how the analysis of the data was conducted and what the results were. Second, from these results a model is created to determine the length of a tournament. Then, this model is used to estimate the influence of different scheduling strategies on this tournament length.

### Analyzing the 2013 PowerTAC Tournament
Each entry in a .trace-file of a game begins with the number of milliseconds from the start of the game. To analyze the game length, the following moments were taken into account:
- _game start_	The entry time is 0 ms
- _game ready_	‘game_ready’ is sent to the database. The actual time is also stored.
- _first tick_	The first tick is activated.
- _last entry_	The last entry is sent to the .trace-file.

Both the games in the final round and the games in the qualifying round were considered. Since it appears that the final round suffered fewer problems, it is also considered separately. From the .trace-files, the following information about the above mentioned moments is retrieved. The numbers are the entry times in milliseconds. 

<table>
<tr>
<td><b><i>both rounds</i></b></td><td><b>game_ready</b></td><td><b>first tick</b></td><td><b>last entry</b></td>
</tr>
<tr>
<td><i>average</i></td><td>3012	(3.0s)</td><td>173143	(2m53s)</td><td>7339647	(2h2m20s)</td>
</tr>
<tr>
<td><i>std. dev.</i></td><td>1092	(1.0s)</td><td>52875	(53s)</td><td>494097	(8m14s)</td>
</tr>
<tr>
<td><i>minimum</i></td><td>2496	(2.5s)</td><td>130106	(2m10s)</td><td>6756773	(1h52m37s)</td>
</tr>
<tr>
<td><i>maximum</i></td><td>10374	(10.4s)</td><td>723142	(12m3s)</td><td>9451993	(2h37m32s)</td>
</tr>
</table>

<table>
<tr>
<td><b><i>final round</i></b></td><td><b>game_ready</b></td><td><b>first tick</b></td><td><b>last entry</b></td>
</tr>
<tr>
<td><i>average</i></td><td>3312 (3.3s)</td><td>183881 (3m4s)</td><td>7402632 (2h3m23s)</td>
</tr>
<tr>
<td><i>std. dev.</i></td><td>1508 (1.5s)</td><td>73593 (1m14s)</td><td>573195 (9m33s)</td>
</tr>
<tr>
<td><i>minimum</i></td><td>2496 (2.5s)</td><td>132665 (2m13s)</td><td>6756773 (1h52m37s)</td>
</tr>
<tr>
<td><i>maximum</i></td><td>10374 (10.4s)</td><td>723142 (12m3s)</td><td>9451993 (2h37m32s)</td
</tr>
</table>

The _game ready_ time can differ relatively a lot with the maximum being more than four times the minimum, but this is not of real concern. The difference between the minimum and the maximum is only eight seconds and since the final round took one day and almost fourteen hours, these eight seconds do not have a significant influence on neither the tournament length nor its predictability.

The time to the _first tick_ is of greater influence. This is roughly the period of time that the brokers and visualizers need to log in at the sim of the game. Here, a big difference can be seen between the fastest (2m10s) and the slowest (12m3s). However, this highest value of the first tick time was caused by an incident. Apparently, a broker failed to connect to the game that took 12 minutes until the first tick. The highest time after that was only 3 minutes and 16 seconds. So, besides one incident, the time where the first tick is activated is between 2 minutes plus 10 seconds and 3 minutes plus 16 seconds. This can be considered as relatively consistent, but still something to take into account.

When considering the results for the _last entry_ it is important to notice that the game length is hugely determined by the number of ticks that the game lasted. Therefore, it is best to see whether this number of ticks is a good predictor for the game length. Each tick should take 5 seconds. It is possible to calculate the average tick time in milliseconds as:

	average tick time = (last entry - first tick) / (game length – 360 - 1)

Here ‘game length’ is the number of ticks and 360 ticks are subtracted since these are needed for the bootstrap and are done separately. The extra tick is subtracted because the last tick is only activated and does not take any time.

The results show that this average is between 5001.6 and 5003.5 milliseconds for roughly 90% of the games. Thus, in those cases the game length is a very good indicator for the time that a game will take. However, there are a few occasions where the average game length is not in this range. During 76 games in the qualifying round and 60 games in the final round these were the average tick times that were not in the given range:

<table width="400">
<tr>
<td  colspan="3"><b>Qualifying Round</b></td><td></td><td colspan="2"><b>Final Round</b></td>
</tr>
<tr>
<td>5033.3</td>   <td>5039.3</td>   <td>5057.4</td>   <td></td>   <td>5007.2</td>   <td>5065.1</td>
</tr>
<tr>
<td>5034.3</td>   <td>5039.7</td>   <td>5060.5</td>   <td></td>   <td>5046.9</td>   <td>5181.5</td>
</tr>
<tr>
<td>5037.3</td>   <td>5048.3</td>   <td>5061.9</td>   <td></td>   <td>      </td>   <td>      </td>
</tr>
</table>

It is unknown why these games lasted longer. It has not yet been possible to find a cause for these extended times in the log-files. In combination with the fact that there are not so many samples, it is difficult to draw conclusions about both the occurrence ratio and the impact of these extensions. Therefore they are ignored during the simulations.

It is also interesting to known that there is a big difference in length of individual ticks in a game. They have a big variety in the range from one to twelve seconds. This could be something to research in the future. For now let us focus on the fact that for 121 out of 136 games the total game length in seconds can be approximated by the number of ticks multiplied with five seconds.

Using the above information, it is possible to calculate exactly at what time in real life the games started and finished. Placing all this information in chronological can show how much time there is between the end of one game and the start of the next. In general, when a game finishes, a new game is started between ten seconds and one and a half minutes later. Also, when two games are started right after each other, the second starts only maximal two seconds after the first. 

Once again, there are a few exceptions to these rules. And once again, it has not yet been possible to find a good explanation for these exceptions in the log-files. Still it seems safe to say that the scheduler takes ten seconds to one and a half minute to determine the best game(s) to start, and actually starting this game takes only one or two seconds.

 
### General Rules for the Tournament Model
From the above analysis several rules for a tournament can be constructed. Once again, it is important to stress out that the amount of samples is fairly small, and thus, the rules can at best only be considered rough estimations.

The total game time is determined as:

	Total game time = initial time + (number of ticks) * 5 seconds

The _initial time_ is determined by the time that the game needs to start together with the time until the first tick. As is mentioned above, the time that a game needs to start is mainly determined by the time the scheduler needs to choose which game will be next. Since this simulator is created to compare different scheduling techniques, this start time is ignored. Different scheduling techniques can have a different impact on this time.

In the analysis could be seen that, besides one exception, the time to first tick is somewhere between 130 and 200 seconds. Therefore, during the tournament simulation the initial time is a randomly chosen number from the same range with a uniform distribution. The number of ticks is determined according to the official specifications.

Tournaments are designed with the 2013 setup. This means there are 7 brokers, each with 2 agents. There are 4 games with 7 brokers, 35 games with 4 brokers and 21 games with 2 brokers. Each game is assigned an initial time and a number of ticks to determine the length of the game. 
Games are scheduled according to four different scheduling strategies:
-	**Random** – _Pick a random game from all games that can be started._
This strategy tries to start a games as soon as possible. Of all games that can be started, a random game is chosen.
-	**Availability** – _Pick a game based on the availability of the agents._
This is the strategy as used in the 2013 tournament. Of all games that can be started, the preferred game is the one that is the biggest. When games have the same size, the preferred game is the one where the brokers participating in this game have the highest number of free agents in total.
-	**Urgency** – _Pick a game based on the urgency that those brokers play a game._
This is a new strategy that also tries to start a new game as soon as possible. The urgency of a broker is determined as the number of all games where that broker participates in that still need to be done. The urgency of a game is the sum of the urgencies of the brokers that participate in that game. The preferred game is the one with the highest urgency.
-	**Backtracking** – _Schedule all games at once in as little time slots as possible._
This strategy works by creating a complete schedule for all games and divide them over as little as possible slots. This strategy is more elaborately described in a previous text.

For the first three strategies, all games were created first and then the tournament with the scheduling is simulated. Instead of actually running these games, the time they would have taken is calculated. This gives a total time that it took that tournament to finish. 

The calculation of the tournament lengths for the backtracking strategy is done differently. Here, it is assumed that the games are divided into 15 slots: 2 slots with 2 games of 7 brokers; 4 slots with 2 games of 4 brokers and 3 games of 2 brokers; and 9 slots with 3 games of 4 brokers and 1 game of 2 brokers. Now the time for each slot is calculated. The game length of all games in the same slot is considered the same, so a random game length is chosen once for all games in the same slot. The initial time is chosen differently for all games in the slot and then the highest time is chosen. The highest is the one that actually determines the length of the slot. This is done for all slots and the sum is the time for the tournament.

### Results from the Simulations
Each simulation is repeated 100.000 times. The results are shown in the next table. 
(Times are in seconds.)
<table>
<tr>
<td></td>   <td><b>Random</b></td>   <td><b>Availability</b></td>   <td><b>Urgency</b></td>   <td><b>Backtracking</b></td>
</tr>
<tr>
   <td><i>Average</i></td>
   <td align="right">1.35∙10<sup>5</sup></td>
   <td align="right">1.30∙10<sup>5</sup></td>
   <td align="right">1.28∙10<sup>5</sup></td>
   <td align="right">1.11∙10<sup>5</sup></td>
</tr>
<tr>
   <td><i>Standard Deviation</i></td>
   <td align="right">4.4∙10<sup>3</sup></td>
   <td align="right">3.9∙10<sup>3</sup></td>
   <td align="right">3.6∙10<sup>3</sup></td>
   <td align="right">2.8∙10<sup>3</sup></td>
</tr>
<tr>
   <td><i>Minimum</i></td>
   <td align="right">1.29∙10<sup>5</sup></td>
   <td align="right">1.23∙10<sup>5</sup></td>
   <td align="right">1.21∙10<sup>5</sup></td>
   <td align="right">1.06∙10<sup>5</sup></td>
</tr>
<tr>
   <td><i>Maximum</i></td>
   <td align="right">1.45∙10<sup>5</sup></td>
   <td align="right">1.39∙10<sup>5</sup></td>
   <td align="right">1.40∙10<sup>5</sup></td>
   <td align="right">1.16∙10<sup>5</sup></td>
</tr>
</table>

In these results, the average time can be seen as a measure for the efficiency of the scheduler. The minimum and maximum times show the range in which these times occurred. The standard deviation is given as well. This can be seen as a measure for the predictability of the scheduler.

It can easily be seen that in this setup, both on efficiency and predictability, the random scheduler performs the worst. The scheduler that uses availability is better. The scheduler that uses urgencies is even slightly better than that and the backtracking scheduler outperforms them all. 

The predictability of the backtracking scheduler can be improved a lot further. The biggest insecurity is caused by the lengths of the slots. It is possible to choose these lengths at the beginning of the tournament. This would increase the predictability of the tournament enormously, since then the standard deviation is determined only by the variance of the initial times. 
	
### Conclusions
The data from the log-files of the 2013 PowerTAC tournament have been used to create a program that can simulate various schedulers. Unfortunately, there were only 136 games. This means that it is difficult to draw conclusions about both the frequency and the impact of the incidents that happened with the games during this tournament. Therefore, the possible occurrence of incidents has not been implemented in the scheduling simulator. This means that it has not been possible to investigate what the impact of incidents will be on the various scheduling strategies. Also, incidents can have a great impact on both the length of a tournament and its predictability. Without a proper method to implement incidents it is difficult to judge the quality of the found conclusions. 

However, it can be expected that for a tournament without incidents, this scheduling simulator will give a good estimate for the tournament length. In this case it looks like the backtracking scheduler will be both the most efficient and best predictable. 

The biggest problem in predicting the tournament length lies in the fact that the games have random length and these lengths are not known beforehand. Choosing these game lengths at the beginning of the tournament, for instance, when the games are created by the scheduler, can hugely increase the predictability of the tournament.  
