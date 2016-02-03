# Example in Project

[Example usage can be found in the source code and can be downloaded.](https://github.com/ikhanage/Glicko2/blob/master/TestConsoleApp/Program.cs)


# How to Use

### Install Nuget Package

  The nuget page for the package can be found [here](https://www.nuget.org/packages/Glicko-2RankingSystem/).

  This package has no external dependencies.

### Create GlickoPlayer Object

           `var player1 = new GlickoPlayer(ratingDeviation: 200);`

  Create a GlickoPlayer Object for the competitor you wish to rank.

### Create a List of Opponents/Matches

           `var player1Opponents = new List<GlickoOpponent>
            {
                new GlickoOpponent(player2, 1),
                new GlickoOpponent(player3, 0),
                new GlickoOpponent(player4, 0)
            };`

  Each opponent is listed with their ranking, deviation and volatility set.  The result of the match is also set:

**Win: 1**

**Draw: 0.5**

**Lose: 0**

### Call GlickoCalculator

           `player1 = GlickoCalculator.CalculateRanking(player1, player1Opponents);`

  The GlickoCalculator is a static class so there's no need to new it up.  Pass the competitor and the list of opponents to the CalculateRanking() function and a GlickoObject is returned.  This can be used to replace the original GlickoPlayer.

### Missing Features/Improvements
1. Can't set the ConvergenceTolerance
2. Calculation/Update function to be put on the GlickoPlayer Object so it can update itself without having to be updated by the GlickoCalculator