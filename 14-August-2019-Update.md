# Summary
* We finished up crowd-sourcing for user preferences
* We have used multiple common statistical methods to confirm that our data and usage of BTL are valid
* We re-visualized our results to ensure a consistent aesthetic
* We have come up with several outlines for how to convey our results in a meaningful manner. In other words, we have been thinking about how to tell our story.

# Data Collection 
We collected a total of 339 responses from workers on MTurk. The workers' responses were first screened for consistency. We included duplicate questions to catch for random, unthoughtful answers. With the quality screening, we eliminated approximately 41% of the results. 

# Evaluating the Quality of our Data
We used two methods to evaluate the quality of the remaining data:
1. The [Fleiss Kappa Statistic](http://www.wpic.pitt.edu/research/biometrics/Publications/Biometrics%20Archives%20PDF/395-1971%20Fleiss0001.pdf) 
2. Using an [agreement metric](http://wolfcry.net/assets/papers/2005-Maximizing-the-Guessability-of-Symbolic-Input.pdf) commonly used in guessability studies creating for user-defined gesture sets

## The Fleiss Kappa Statistic
Across our surveys, we got a mean Fleiss Kappa statistic of 0.611. According to [Landis & Koch](https://www.jstor.org/stable/2529310?seq=1#metadata_info_tab_contents), this implies a substantial agreement.

This was the metric used by Andrew Horner to describe the quality of responses in ["The Correspondence of Music Emotion and Timbre in Sustained Musical Instrument Sounds"](researchgate.net/publication/286187365_The_Correspondence_of_Music_Emotion_and_Timbre_in_Sustained_Musical_Instrument_Sounds). The kappa statistics he provided for his data were substantially lower, ranging from 0.026 to 0.22 (for his different experiments). 

## Agreement Metric from Guessability Studies 
Evaluating our responses using an agreement metric, across our surveys, we got a mean score of 0.653. Like the Fleiss Kappa Statistic, the agreement score can range from 0 to 1. Data with completely unique responses will have a score of 0, and data with complete agreement will have a score of 1. 

I think we should probably just report the Kappa Statistic, as that is by far a more commonly used metric (52055 citations).

# Data Compatibility with BTL 
To evaluate whether our data can be modeled using BTL, we calculated a p-value for our data. 

We firstly made the following assumption: BTL fits our data well if it can predict the preference probabilities between any two products of our set. Let's call these two products prod_A and prod_B. Rephrasing: BTL performs well if the predicted probability P_pred(prod_A > prod_B) is close to the actual percentage of participants that picked prod_A over prod_B (denote P_actual(prod_A > prod_B)).

With that assumption, we set our null hypothesis as follows: The difference between the predicted probabilities and the actual probabilies should equal to 0. 

It follows that our alternative hypothesis is: The difference between the predicted probabilites and the actual probabilities is > 0. 

We designated the significance level (alpha) as 0.05 before performing the test. 

We found the p-values via firstly calculating a z-score. We found that all our p-values are greater than 0.05. Hence, we could not reject our null hypothesis. Thus BTL fits our data well. 

# Re-visualization
We re-visualized our findings using a similar style for purposes of coherence. We decided on using the 4 following visualization methods:
* Bump Chart
* Categorical Strip Plot (previously Parallel Coordinates Chart)
* Radar Chart
* Heat-map 
We have one skewed data point that we verified as correct. We are not quite sure how to handle it from a visualization point of view.

## Bump Chart

## Categorical Strip Plot
The following strip plot presents the BTL scale-ratio values of each product for each attribute. 
![strip plot](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/BTLScaleScoreParallel.png?token=AIPBIIYJABSFHZ5B6CONEK25LTO7W)

## Radar Chart
The following radar charts present attribute BTL scale-ratio values of each product. We present here one set of uncropped graphs and one set of cropped graphs. 

### Uncropped
![radar](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/Radar.png?token=AIPBII44ESXFC37RCM3ETCK5LTPBY)

### Cropped
![radar cropped](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/radarCrop.png?token=AIPBII5SP454WQNMZ5P5E3C5LTQRE)

## Heat-map
The following graphs compare products for each attribute. The darker the color of a cell, the more positive votes its "row product" received when compared to its "column product". There are also more examples below.
![heat-map](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/heatMaps.png?token=AIPBII3AW2Q7OV7AWTKU7XK5LTQAC)

# Outline
Refer to the PDF document