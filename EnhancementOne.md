---
layout: default
title: Enhancement One
---

[Return]({{ '/' | relative_url }}) | 
[Enhancement Two]({{ '/EnhancementTwo.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementThree.html' | relative_url }})

# Enhancement One: Software Design and Engineering
## Overview
The first enhancement that I made to my Android weight tracking application was focused on improving  its software design, organization, and usability.
The original application contained several responsibilities within MainActivity, making the code difficult to maintain and expand. To address this,
I reorganized the application using dedicated Java classes and Fragments, introduced bottom navigation, and added new features for visualizing weight 
history and estimating body-fat percentage. These improvements helped separate the application's interface from its underlying logic while making it 
easier to maintain and add functionality.

## Application Screenshots
![Weight history Cards]({{ '/Screenshots/Weightcards.png' | relative_url }}){: width="30%"} &nbsp; ![Weight history line graph]({{'/Screenshots/WeightGraph.png' | relative_url }}){: width="30%"} &nbsp; ![BodyfatCalculator]({{ '/Screenshots/Calculator.png' | relative_url }}){: width="30%"}

## Enhancement narrative
For my first enhancement, I chose to improve an Android weight-tracking application that I originally developed for a mobile development course at SNHU. My initial goal was to add a line graph for visualizing weight changes and a body-fat percentage calculator. However, after returning to the project, I realized that the original code had several issues with organization and separation of responsibilities. Much of the application's functionality was concentrated in `MainActivity`, which made it difficult to understand and modify. I decided that improving the application's structure would be just as important as adding the new features.

To address this, I moved weight management, goal-weight calculations, graph processing, and body-fat calculations into dedicated Java classes. I also separated the user interface into Fragments for weight entries, the line graph, and the body-fat calculator. These Fragments handle user interaction while the supporting classes manage data retrieval and calculations. For example, `WeightGraphFragment` retrieves the current user's weight records through `WeightRepository`, which communicates with the SQLite database. These records are then passed to `WeightGraphDataProcessor`, which filters invalid measurements, converts date strings into date objects, and sorts the records chronologically before they are displayed using MPAndroidChart. This separation makes the individual components easier to understand, modify, and test independently.

For the body-fat calculator, I used the U.S. Navy circumference-based estimation formulas, which use measurements such as height, waist, neck, and hips to estimate body-fat percentage. The `BodyFatFragment` handles measurement inputs and displays the results, while `BodyFatCalculator` performs the calculations and validates the supplied values. Separating these responsibilities allowed me to test the calculations without relying on the Android interface. I also introduced bottom navigation to organize the application's features. My original plan involved using radio buttons to switch between the weight-entry display and graph, but this became impractical as additional features were introduced.

To verify the new functionality, I implemented 17 JUnit tests across two test classes, all of which passed. Seven tests covered graph data processing, including chronological sorting, missing records, duplicate dates, invalid measurements, and invalid dates. The remaining ten tests verified the body-fat calculations using expected results for both formulas, invalid measurements, nonfinite values, and boundary conditions. I also manually tested the application during development to check that the new navigation and features worked alongside the existing weight-management functionality. These checks were particularly important because reorganizing the original code created opportunities for previously working features to be affected.

I believe this enhancement primarily demonstrates progress toward Course Outcome 4 through the application of software engineering principles to improve the organization, maintainability, and functionality of an existing application. Outcome 3 is supported by the implementation of chronological data processing and automated testing to evaluate the correctness of my solutions. I also addressed Outcome 5 by incorporating input validation and testing invalid or unexpected values to improve the application's reliability. The original code review and this narrative demonstrate Outcome 2 by communicating my technical decisions and explaining the reasoning behind them. Finally, although this was an individual project, I believe Outcome 1 is supported to a lesser extent through incorporating instructor feedback and considering how the application's design and documentation could be understood and maintained by other developers.

One of the biggest challenges was realizing how much work would be involved in reorganizing code that already functioned. Returning to the project after several months also made me recognize the importance of readable code and documentation, since I sometimes struggled to understand my own earlier implementations. 

Overall, this enhancement taught me that improving software is not always as straightforward as adding features. What initially seemed like a few relatively simple additions became a larger process of reconsidering how the application was organized. It also reinforced some of the Agile development principles I learned in previous courses, particularly the importance of adapting designs as requirements change and improving software incrementally.

---

## Relevant Source Code
### Application Architecture
- [MainActivity.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/MainActivity.java)
- [WeightRepository.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/WeightRepository.java)
- [WeightEntriesFragment.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/WeightEntriesFragment.java)

### Graph Visualization
- [WeightGraphFragment.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/WeightGraphFragment.java)
- [WeightGraphDataProcessor.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/WeightGraphDataProcessor.java)

### Body-Fat Calculator
- [BodyFatFragment.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/BodyFatFragment.java)
- [BodyFatCalculator.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/BodyFatCalculator.java)

### Unit Tests
- [WeightGraphDataProcessorTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/test/java/com/snhu/projecttwopaulbattista/WeightGraphDataProcessorTest.java)
- [BodyFatCalculatorTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/test/java/com/snhu/projecttwopaulbattista/BodyFatCalculatorTest.java)

---

[View Enhanced Android Application](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/WeightTracker_Final) |
[View Original Artifact](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/UnenhancedArtifact)

---
[Return]({{ '/' | relative_url }}) | 
[Enhancement Two]({{ '/EnhancementTwo.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementThree.html' | relative_url }})
