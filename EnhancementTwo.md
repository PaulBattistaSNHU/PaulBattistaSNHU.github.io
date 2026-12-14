---
layout: default
title: Enhancement Two
---

[Return]({{ '/' | relative_url }}) | 
[Enhancement One]({{ '/EnhancementOne.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementThree.html' | relative_url }})

# Enhancement Two: Algorithms and Data Structures
## Overview
The second enhancement to my Android weight-tracking application focused on implementing a weight-prediction feature using historical measurements.
I developed an ordinary least-squares linear regression algorithm to identify trends in recorded weights and estimate a user's weight on a selected
future date. This involved processing date information, using a HashMap to organize measurements efficiently, and integrating the algorithm into the
existing application through a dedicated Prediction Fragment. The enhancement demonstrates the practical application of algorithms and data structures
to provide additional functionality.

## Screenshots
![PredictionScreen]({{ '/Screenshots/PredictionScreen.png' | relative_url }}){: width="45%"} &nbsp; ![PredictionScreen2]({{ '/Screenshots/PredictionScreen2.png' | relative_url }}){: width="45%"}

---

## Enhancement Narrative

  For my second enhancement, I continued developing the Android weight-tracking application that I originally created for CS 360 at SNHU. My goal was to implement a feature that could use previously recorded weight measurements to predict a user's weight on a selected future date. I chose this feature because it provided an opportunity to apply algorithms and data structures to a practical problem while building on the improvements made during my first enhancement.

  To accomplish this, I implemented ordinary least-squares linear regression, which identifies a linear trend in historical measurements and uses that trend to estimate future values. Since the application stores measurement dates as strings, I first needed to convert them into numerical values representing the number of days elapsed since the earliest measurement. The algorithm then calculates the slope of the best-fit line using the relationship between elapsed days and recorded weights. The slope represents the estimated daily change in weight, while the intercept represents the estimated starting weight. These values are then used to calculate a prediction for the user's selected date.

  Another important consideration was how to handle multiple measurements recorded on the same day. I decided to average these measurements so that days with more entries would not have a greater influence on the regression. To accomplish this, I used a HashMap to group measurements by date and store their total weight and count. This allowed me to process the measurements efficiently without repeatedly searching through a list. The algorithm has an average time complexity of O(n) and an additional space complexity of O(k), where n represents the number of measurements and k represents the number of unique dates.
  
  I considered other approaches, including moving averages and exponential smoothing, but selected linear regression because I wanted the application to estimate weight on a specific future date rather than simply smooth fluctuations in previous measurements. Although regression assumes that the historical trend will continue, it provides a straightforward way to calculate a rate of change and extend that trend into the future.
  
  I implemented JUnit tests to verify the algorithm's behavior with different inputs, including duplicate dates, unsorted records, insufficient data, and invalid measurements. These tests allowed me to verify the calculations independently of the Android interface. I also integrated the algorithm into a dedicated Prediction Fragment, allowing users to select a date and view their estimated weight through the application's bottom navigation.
  
  To further evaluate the algorithm, I used 12 measurements from my own weight records between September 2 and September 16 to calculate a prediction for October 15. The resulting estimate was approximately 164.74 pounds, compared with my actual recorded weight of 166 pounds. This represented an absolute prediction error of approximately 1.26 pounds. During this period, I was following a relatively consistent routine involving calorie intake and expenditure, which may have contributed to the similarity between the predicted and actual values. Although this was a promising result, it represents only one comparison and does not establish that the algorithm would perform equally well under different circumstances.
  
  I believe this enhancement primarily demonstrates Course Outcome 3 through algorithm design, appropriate data structure selection, complexity analysis, and testing. It also supports Outcome 4 through integrating the prediction feature into a functioning Android application and Outcome 2 through communicating the algorithm's results and explaining my technical decisions. Input validation and handling unexpected data demonstrate some consideration of Outcome 5, although my database enhancement addresses security more directly. Outcome 1 is less directly represented, but documenting my decisions and incorporating instructor feedback have helped me consider how my work can be evaluated and understood by others.

  One of the biggest lessons I learned was how much data preparation affects the results of an algorithm. What initially seemed like a straightforward regression calculation required additional consideration of date formats, duplicate measurements, and invalid inputs. I also gained a better understanding of the tradeoffs involved in choosing data structures and prediction methods. While the real-world comparison produced a relatively close estimate, I recognize that weight changes are not always linear and that the algorithm cannot account for changes in behavior or other circumstances. Overall, this enhancement helped me better understand how algorithm design, data processing, and testing can be combined to solve practical problems.

## Relevant Source Code

- [WeightPredictionCalculator.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/WeightPredictionCalculator.java)
  — Implements linear regression and date-based data processing.

- [PredictionFragment.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/PredictionFragment.java)
  — Allows users to select a prediction date and view the result.

- [WeightPredictionCalculatorTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/test/java/com/snhu/projecttwopaulbattista/WeightPredictionCalculatorTest.java)
  — Verifies the algorithm using different input scenarios.

---
[View Enhanced Android Application](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/WeightTracker_Final) |
[View Original Artifact](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/UnenhancedArtifact)

---
[Return]({{ '/' | relative_url }}) | 
[Enhancement One]({{ '/EnhancementOne.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementThree.html' | relative_url }})
