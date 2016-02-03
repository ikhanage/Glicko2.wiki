# Classes

**GlickoPlayer(double rating = 1500, double ratingDeviation = 350, double volatility = 0.06)**

  This object is the basis of the Glicko-2 implementation. The rating, deviation and volatility are set for the algorithm to use.  The default values are suitable for a new unranked player.

  The algorithm will update these values and these updated values should be saved for future use.

**GlickoOpponent(GlickoPlayer opponent, double result)**

**GlickoOpponent(double rating, double ratingDeviation, double result, double volatility = 0.06)**

  The GlickoOpponent is another key part of the algorithm.  A list of opponents must be passed into the calculation for it to work.

  GlickoOpponent inherits from GlickoPlayer and has an extra _Result_ field which determines score changes.

# GlickoCalculator
**static GlickoPlayer CalculateRanking(GlickoPlayer competitor, List<GlickoOpponent> opponents)**

  The GlickoCalculator is a static class which takes as parameters the competitor, whose score you wish to determine, and a list of his/her opponents.  This will return an updated version of the competitor object with new values which should be saved/used after calculation.