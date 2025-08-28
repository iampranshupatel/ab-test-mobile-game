# Cookie Cats Game - A/B Testing Mobile Game Retention

This project analyses A/B test results for the mobile game *Cookie Cats*, evaluating the effect of gate placement on player retention. The main goal of this project is to determine whether moving the first progression gate from level 30 (control group) to level 40 (test group) impacts player retention over 1-day and 7-day periods.

## Business Problem

The mobile gaming industry faces a persistent challenge: **maintaining player engagement**. **Retention** is a key metric that measures how successful a game is at keeping players engaged over time. Optimising retention is crucial for fostering a loyal player base, which is essential for a game’s long-term success.

![Cookie Cats](cookiecats_image.jpeg)

*Cookie Cats* is a popular mobile puzzle game where players connect coloured tiles to clear the board and advance to the next level. The game features progression gates that can either be passed by in-app purchases or waiting, and their placement plays a significant role in the player’s experience.

![Progression gates](gate_img.png)

The developers of *Cookie Cats* faced a critical question: <br>
Should the first progression gate be placed at level 30, or would shifting it to level 40 improve player retention? 

To answer this question, an A/B test was conducted. Players were split into two groups: the control group, where the gate was placed at level 30, and the test group, where the gate was placed at level 40.

The primary objective of this project is to analyse the A/B test data to determine whether the gate placement affects player retention, and if so, which placement results in better retention rates.

## A/B Testing Methods and Analyses
To provide a data-driven answer to this question, we performed the following steps in our analysis:

1. **Exploring the Dataset:** We started by understanding the dataset, which contains retention rates for both the control (gate_30) and test (gate_40) groups.
2. **Visual Exploration:** Using visualisation techniques, we assessed the distribution of 1-day and 7-day retention rates across the two groups to identify any clear patterns.
3. **Hypothesis Testing (Statistical Analysis):** We conducted statistical tests to determine if the difference in retention rates between the two gate placements is statistically significant.
4. **Effect Size:** We calculated the effect size to understand the practical significance of any observed differences in retention rates.
5. **Bootstrapping:** We applied bootstrapping techniques to assess the robustness of our results and provide a more reliable inference about the true impact of gate placement.

## Conclusion
Based on the analysis, we conclude that there is no strong statistical evidence to suggest that shifting the gate from level 30 to level 40 improves player retention. In fact, we observed that the control group (gate_30) showed slightly higher retention rates, especially for 1-day and 7-day retention.

Through these findings, we provide strategic recommendations for Cookie Cats' development team to maintain the gate at level 30 in order to maximise player retention and engagement.
