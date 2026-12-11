---
layout: default
title: Enhancement One
---

[return]({{ '/' | relative_url }}) | 
[Enhancement Two]({{ '/EnhancementTWo.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementThree.html' | relative_url }})

# Enhancement One: Software Design and Engineering
## Overview
The first enhancement that I made to my Android weight tracking application was focused on improving  its software design, organization, and usability.
The original application contained several responsibilities within MainActivity, making the code difficult to maintain and expand. To address this,
I reorganized the application using dedicated Java classes and Fragments, introduced bottom navigation, and added new features for visualizing weight 
history and estimating body-fat percentage. These improvements helped separate the application's interface from its underlying logic while making it 
easier to maintain and add functionality.

## Application Screenshots
![Weight history Cards]({{ '/Screenshots/Weightcards.png' | relative_url }}){: width="300"}![Weight history line graph]({{ '/Screenshots/WeightGraph.png' | relative_url }}){: width="300"}![BodyfatCalculator]({{ '/Screenshots/Calculator.png' | relative_url }}){: width="300"}
