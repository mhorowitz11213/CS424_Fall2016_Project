Matthew Horowitz, Mahd Rai, Kaya (Shambhawi) Sharma

SECTION 1: Build Your Final Visual Analytics Interface

1. Project overview and analytical questions
- Developed an interactive visual analytics interface for investigating bus headway reliability across selected Chicago CTA routes.
- The project uses collected bus observations, including actual and predicted arrival times, actual and predicted headways, stop locations, directions, and observational comments.
- The primary objective is to understand how consistently buses maintain expected headways and identify locations where service irregularities occur.
- The interface is designed to support the following analytical questions:
  - How do observed and predicted headway distributions differ across bus routes?
  - Where do bus bunching and unusually long headways occur?
  - How does headway reliability vary across individual stops and directions?
  - Which stops demonstrate relatively consistent service, and which exhibit greater irregularity?
  - How do neighborhood demographic characteristics relate spatially to the selected bus routes?
2. Multiple complementary visualizations
The interface integrates five visualizations, each addressing a different aspect of bus reliability.

1. Geographic map: Chicago CTA bus routes
- Displays CTA route geometries, observed bus-stop locations, and the Chicago city boundary.
- Supports geographic exploration of the locations where observations were collected.
- Includes an optional community-area demographic overlay.
- Users can select a demographic measure, including poverty, unemployment, housing crowding, educational attainment, income, and hardship.

2. Predicted headways and exponential model
- Displays the distribution of predicted headways in five-minute intervals.
- Overlays a route-specific exponential model to provide a reference for examining the observed distribution.
- Allows comparison between the selected routes.

3. Observed headway comparison
- Displays the distribution of actual intervals between successive buses.
- Uses five-minute bins to compare the selected routes.
- Helps identify short headways, long gaps, and differences in observed service patterns.

4. Headway imbalance and bunching diagnostic / stop-level target chart
- Examines relationships between previous and subsequent headways.
- Uses scatterplot tooltips to expose observation-level details, including route, direction, stop, and comments.
- The accompanying bar chart compares the number of buses meeting and missing the existing headway target criteria at each stop.

5. Stop reliability ranking
- Introduces a composite reliability score ranging from 0 to 100 for each route-stop-direction combination.
- Ranks stops from highest to lowest reliability.
- Uses color to distinguish High, Moderate, and Low reliability levels.
- Hovering over a bar exposes the underlying metrics and four component scores.

3. Coordinated interactions
The visualizations are integrated through shared parameters and coordinated filtering rather than functioning as independent charts.

- Route comparison
- Users can select Route A and Route B using dropdown menus.
- The route selections update the relevant charts, including predicted headways, observed headways, and route-level comparisons.
- The geographic map highlights the selected routes.
- Direction filtering
- Users can independently enable or disable North, South, East, and West directions.
- Direction filters are applied across the relevant visualizations, allowing users to investigate directional differences.
- Demographic overlay
- Users can toggle the demographic layer on the map.
- A dropdown allows users to change the demographic measure displayed in the choropleth.
- This supports exploration of the spatial relationship between transit routes and neighborhood characteristics.
- Stop visibility
- A Show All Stops control allows users to change the stops displayed in the existing target-comparison chart.
- The reliability ranking also incorporates the route and direction filters.
- Details on demand
- Hovering over individual observations in the headway diagnostic reveals the underlying observation details.
- Hovering over a reliability bar reveals the score, component metrics, and observation count.
These interactions allow users to move between route-level, stop-level, directional, and geographic perspectives.

4. Meaningful analytical interactions and navigation
- Route selection supports direct comparison between two bus routes.
- Direction checkboxes allow users to isolate particular directions and examine how service patterns differ.
- The demographic overlay allows users to investigate different socioeconomic measures in the geographic context of transit routes.
- Hover interactions provide access to detailed information without overcrowding the visualizations.
- Zooming and panning have been incorporated into the visualization specification:
  - Geographic map: scroll to zoom, drag to pan, and double-click to reset.
  - Predicted headway distribution: zoom and pan along the chart axes.
  - Observed headway comparison: zoom and pan along the chart axes.
  - Headway imbalance scatterplot: zoom and pan across both axes.
  - Stop reliability ranking: zoom and pan along the numerical score axis.
These navigation features help users investigate specific regions and value ranges without losing the broader analytical context.

5. New functionality: Composite stop-level reliability analysis
This is one of the most important additions to the Assignment 3 implementation.
- Introduced a fifth visualization that calculates and ranks stop-level reliability.
- Each bar represents a unique combination of route, stop, and direction.
- The reliability score combines four dimensions of service performance:
  1. Headway adherence.
  2. On-time performance.
  3. Bus bunching.
  4. Passenger waiting-time irregularity.
- Each component is normalized to a 0–100 scale.
- The four component scores are combined using equal weights to produce an overall reliability score.
Reliability classification:
Score	Classification
70–100	High
40–69	Moderate
Below 40	Low

- The ranking is calculated across all scored stops before applying the display filters.
- This allows the relative ranking to remain consistent when users change which routes or directions are visible.
- Stops with fewer than two usable headway pairs are excluded from scoring.
- Hovering over a bar reveals:
  - Number of observations.
  - Average actual and predicted headway.
  - Longest observed headway.
  - Early, on-time, and late bus counts.
  - Number of bunched headways.
  - Average and worst arrival delay.
  - Headway variability.
  - Estimated additional passenger waiting time.
  - Individual component scores.
Initial analytical findings from the implementation:
- 22 route-stop-direction combinations received reliability scores.
- 15 were classified as High, 2 as Moderate, and 5 as Low.
- Route 66 at Grand and Kingsbury (Westbound) received the lowest reported score of 16.7.
- Several Route 157 and Route 36 observations appeared among the highest-ranked stops.
- Route 8 at Halsted and Taylor (Northbound) was excluded because it had only one usable observation.
These results demonstrate how the new visualization can identify locations that warrant further investigation.

6. Methodology and supporting literature
The reliability ranking combines established transit-performance concepts with a project-defined composite scoring model.

- Headway regularity
- Uses the variability of actual-versus-predicted headway deviations, normalized by mean predicted headway.
- The resulting measure is mapped to a score using the selected 0.21 and 0.75 thresholds.
- The thresholds are intended to reference the Transit Capacity and Quality of Service Manual's headway regularity levels of service.
- On-time performance
- Classifies buses as early, on time, or late based on their difference from the predicted arrival timestamp.
- The current implementation considers buses on time when they arrive between one minute early and five minutes late.
- This window is consistent with the criteria already used in the existing target-comparison visualization.
- Bus bunching
- Measures the proportion of observed headways at or below two minutes.
- This provides an indicator of closely spaced bus arrivals.
- The threshold is informed by research on bus bunching characteristics by Feng and Figliozzi.
- Passenger waiting-time irregularity
- Uses the relationship between headway variability and the additional waiting time experienced by passengers arriving randomly.
- The estimated additional wait is calculated as:
\[
W_{\text{extra}}=\frac{\bar{h}\,CV^2}{2}
\]

- This is based on the relationship between headway variability and passenger waiting time discussed in the transit reliability literature.

- Composite aggregation
- Each of the four components is normalized to a 0–100 scale.
- Equal weighting is used to combine the component scores into an overall ranking.
- The use of a composite indicator is informed by the OECD/JRC Handbook on Constructing Composite Indicators.

7. Evaluation-driven refinement
The assignment specifically requires at least two observations or design decisions informed by your Assignment 3 evaluation.

Refinement 1: Improving stop-level comparison and interpretability
- Assignment 3 included a stop-level target-comparison visualization.
- The earlier visualization primarily showed counts of buses meeting and missing the target.
- This made it difficult to understand the relative reliability of stops with different numbers of observations.
- For Assignment 4:
  - Added a separate ranked reliability visualization.
  - Introduced a normalized 0–100 score.
  - Added color-coded reliability classifications.
  - Included component-level metrics in the tooltip.
- Before: Users could compare counts of buses meeting or missing the target.
- After: Users can compare stops using a multidimensional reliability measure and investigate the factors contributing to their scores.

Refinement 2: Improving exploration and navigation
- The earlier interface provided route and direction filters, but users could still be restricted to the default view when examining dense geographic or numerical visualizations.
- For Assignment 4:
  - Added zooming and panning across the visualizations.
  - Added double-click reset behavior.
  - Improved the ability to inspect specific ranges and geographic locations.
- Before: Users primarily explored the charts through filtering and hovering.
- After: Users can navigate into particular data regions and examine detailed patterns while retaining the existing filtering controls.
Important: These are defensible design decisions, but the first sentence of each refinement must reflect actual Assignment 3 feedback or observations. If your evaluation did not identify these problems, don't claim that it did. You can instead describe them as refinements motivated by your own evaluation of the prototype.

8. Implementation and technical approach
- Developed the interface using Curio and Vega-Lite.
- Reused the existing data-processing workflow and visualization specification from Assignment 3.
- Used the shared observation dataset to support multiple visualizations.
- Implemented analytical calculations using Vega-Lite transformations, including:
  - Filtering.
  - Calculated fields.
  - Aggregations.
  - Grouping by route, stop, and direction.
  - Ranking.
  - Conditional color encoding.
- Incorporated geographic data layers for the Chicago city boundary, community areas, and CTA route geometries.
- Used shared parameters to coordinate route and direction filters across the interface.
- Implemented tooltips for observation-level and stop-level details.

9. Limitations and considerations
- Small observation counts
- The dataset contains relatively few observations for many stops, generally between two and six.
- Reliability scores should therefore be interpreted as descriptive estimates rather than definitive assessments of long-term CTA performance.
- A stop with two observations can receive a high score despite insufficient evidence to establish consistent service.
- Predicted headway as a schedule proxy
- The dataset does not contain official CTA timetable data.
- Predicted Ventra headways are therefore used as a proxy for expected service intervals.
- This introduces uncertainty into the headway-adherence component.
- Composite score assumptions
- The four components are equally weighted.
- The weights and classification cutoffs are analytical design choices rather than officially validated CTA performance standards.
- Different weighting schemes could produce different rankings.
- Bunching threshold
- The implementation uses a threshold of two minutes or less.
- The cited research uses a threshold of under two minutes, so the inclusive boundary is a deliberate adjustment for the resolution of the collected data.
- Missing observations
- Stops without sufficient valid headway pairs are excluded.
- This means not all stops can be compared using the composite reliability score.
- Interpretation of demographic data
- Demographic overlays provide neighborhood-level context.
- They do not establish a causal relationship between socioeconomic characteristics and bus reliability.
- Model and metric interpretation
- The reliability score is a project-defined composite indicator, not an official CTA reliability rating.
- The score is intended to support exploratory comparisons and identify patterns for further investigation.

SECTION 2: Investigate Your Data and Report Findings

Finding 1: On-time arrivals can still produce irregular service and bus bunching
Analytical question

Do buses that arrive close to their predicted arrival times necessarily provide regular service intervals for passengers?

![Analytical Question](Screenshots/A1.png)

At 900 W Taylor, Route 157 eastbound showed a pronounced bunching pattern even though the observed buses arrived close to their predicted arrival times.

The observations show three buses arriving within approximately four minutes, followed by a 20-minute gap. The comments recorded alongside these observations also describe closely spaced buses and a subsequent service gap.

Interpretation and limitations

This suggests that arrival-time punctuality alone is insufficient to describe passenger-facing service reliability. A bus can arrive close to its predicted time while the spacing between consecutive buses remains highly irregular. Passengers may therefore experience bunching followed by a longer wait, even when individual arrival-time deviations appear small.

However, this is a five-observation sample at one stop on one route and direction. It demonstrates a pattern in the recorded observations, not a persistent characteristic of Route 157 throughout its entire service.

Finding 2: Some stops exhibit severe bunching rather than simply delayed service

Analytical question

Are the largest reliability problems in the dataset associated with buses running late, or with buses arriving too close together?

![Analytical Question](Screenshots/A2.png)
![Analytical Question](Screenshots/A2-zoomed.png)

Finding

Route 66 at Grand and Kingsbury westbound received the lowest reliability score in the current ranking: 16.7 out of 100.

The three observed headways were 0, 1, and 0 minutes. All three therefore fall within the chart's two-minute bunching threshold.

The data also contains comments describing buses arriving one after another. This supports the interpretation that the low score is associated with severe bunching in the observed sample.

Interpretation and limitations

The result illustrates why counting late arrivals alone may miss important service problems. Bunching can create an uneven passenger experience even when some buses are not classified as late.

However, this stop has only three observations. A score based on three observations is highly sensitive to individual events. The score should be treated as an indication of a possible reliability problem requiring further observation, not proof that this stop consistently experiences the worst service.

Finding 3: Reliability can differ substantially between stops on the same route
Analytical question

Does service reliability remain consistent across different stops and directions on the same bus route?

![Analytical Question](Screenshots/A3.png)

Route 36 · Broadway and Granville · Southbound
19–21
minutes between buses
- Five recorded headways: 20, 19, 21, 20, and 20 minutes.
- All five arrivals were within the -1 to +5 minute on-time window.
  
Route 36 · Broadway and Wilson · Northbound
3–10
minutes between buses
- Five recorded headways: 10, 9, 3, 4, and 6 minutes.
- Two of the five arrivals were more than five minutes early relative to the predicted time.

The southbound observations at Broadway and Granville show relatively consistent spacing, while the northbound observations at Broadway and Wilson show considerably shorter and more variable intervals.

Interpretation and limitations

This suggests that service patterns can vary across locations and directions even within the same route. A route-level average could conceal local differences that matter to passengers.

However, the two groups were observed at different stops and in different directions. The comparison cannot establish whether the difference is caused by direction, stop location, traffic conditions, scheduling, or another factor. Each group also contains only five observations. More observations collected across comparable times would be needed to establish a persistent difference.

Finding 4: Do neighborhoods with greater socioeconomic hardship experience different levels of observed bus reliability?
Analytical question

Is there an observable relationship between neighborhood socioeconomic conditions and the reliability of CTA bus service at the stops included in the dataset?

![Analytical Question](Screenshots/A4-hardship.png)
![Analytical Question](Screenshots/A4-poverty.png)
![Analytical Question](Screenshots/A4.png)

Are the lowest-reliability stops concentrated in community areas with higher hardship scores?
Yes, but the relationship is not consistent across all stops.
- The lowest-ranked stop, Route 66 at Grand and Kingsbury westbound, is located in a community area with a hardship score of 1.0, which is above the citywide average of 43.9.
- The second-lowest stop, Route 157 at 900 W Taylor eastbound, is located in a community area with a hardship score of 15.0, which is below the citywide average.
- The highest-ranked stop, Route 157 at 900 W Taylor westbound, is located in a community area with a hardship score of 15.0, which is also below the citywide average.
- There is a difference between bus stops in the same community area. For example, Route 157 at 900 W Taylor eastbound and westbound are located in the same community area, but they received very different reliability scores.
- There is no clear pattern between the reliability scores and the poverty rate of the community areas. The lowest-ranked stop is located in a community area with a poverty rate of 12.9%, which is below the citywide average of 16.8%. The second-lowest stop is located in a community area with a poverty rate of 20.6%, which is above the citywide average. The highest-ranked stop is located in a community area with a poverty rate of 20.6%, which is also above the citywide average.

A question the data cannot adequately resolve
Unresolved question: Are these reliability patterns representative of CTA service throughout the day and across different operating conditions?

The current dataset cannot adequately answer this question because:
- The dataset contains only 102 observations across 10 routes.
- Individual route-stop-direction groups often contain only two to six observations.
- The observations were collected on different dates and at different times.
- There is insufficient coverage to compare peak and off-peak periods systematically.
- There is no comprehensive record of traffic conditions, weather, service disruptions, or other operational factors.
- The predicted arrival times are used as a reference, but they should not automatically be interpreted as official scheduled arrival times.

Consequently, the current analysis can identify patterns in the collected observations, but it cannot establish whether those patterns represent long-term CTA service reliability.

A larger dataset collected across multiple days, time periods, and operating conditions would be necessary to answer this question.

SECTION 3: Document the Evolution of Your Project

SECTION 4: Development Process and Individual Contributions

SECTION 5: Advanced Analytics or AI Integration
Analytical objective

- The advanced analytics feature introduces an interactive, weighted reliability model that allows users to investigate how different definitions of bus service quality affect the reliability rankings of Chicago CTA bus stops.

- The feature addresses the question: How sensitive are bus-stop reliability rankings to different definitions of service quality?

- Rather than assuming that all dimensions of reliability are equally important, users can adjust the relative importance of four dimensions: headway regularity, on-time performance, bus bunching, and passenger waiting time.

Implementation

- The feature was implemented directly within the existing Vega-Lite specification in Curio.

- Four interactive range sliders were added using Vega-Lite parameter bindings. Each slider controls the relative importance of one reliability dimension.

- The underlying component scores were already calculated in the existing analytical pipeline. These include:

    -- Headway regularity, based on variability in observed versus predicted headways.

    -- On-time performance, based on the proportion of observations within the accepted arrival window.

    -- Bus bunching, based on the proportion of observed headways that are not two minutes or less.

    --  Passenger waiting time, based on estimated waiting-time inflation caused by irregular headways.

- The four component scores are combined using a normalized weighted-average formula to produce an overall reliability score between 0 and 100.

- The weights are normalized by their sum, meaning that users can independently adjust the sliders while the model automatically calculates their relative contributions.

- Whenever a slider changes, Vega-Lite recalculates the overall reliability scores. The stop rankings and reliability classifications are consequently updated.

- The existing reliability categories are retained: High (70 or above), Moderate (40–69), and Low (below 40).

Analytical example: Bunching-focused reliability

- To demonstrate the feature, two analytical scenarios can be compared.

- In the baseline scenario, all four dimensions receive equal importance (25% each).

- In the second scenario, bus bunching receives greater importance: regularity 15%, punctuality 15%, bunching 50%, and passenger waiting time 20%.

- This comparison investigates whether stops with frequent bunching receive substantially different reliability ratings when bunching is prioritized.

- Route 66 Grand and Kingsbury (Westbound) provides an example of a poorly performing stop in the baseline analysis, with an overall reliability score of 16.7.

- Its component-level metrics can be examined to understand how bunching contributes to its overall rating.

- Comparing the two scenarios makes it possible to identify stops whose reliability classifications remain consistently poor and stops whose rankings are more sensitive to the selected weights.

Usefulness

- The feature allows users to explore alternative definitions of transit reliability without modifying the underlying observations.

- It exposes trade-offs between different dimensions of service quality that would otherwise be hidden by a single fixed composite score.

- It also supports stakeholder-oriented analysis. For example, a passenger-focused assessment may prioritize waiting time, whereas an operational assessment may assign greater importance to bunching and headway regularity.

- The feature therefore turns the reliability ranking into an interactive analytical model rather than a static visualization.

Scenario A: Equal weighting (25% each)
We assume that all four dimensions of reliability are equally important. The resulting reliability scores and classifications are as follows:

![Scenario A](Screenshots/Scenario_A.png)

Scenario B: Bunching-focused weighting (15%, 15%, 50%, 20%)
We assume that bus bunching is the most important dimension of reliability. The resulting reliability scores and classifications are as follows:

![Scenario B](Screenshots/Scenario_B.png)

This comparison shows that Route 66 Grand and Kingsbury (Westbound) remains the lowest-ranked stop in both scenarios, but its score decreases further when bunching is prioritized. Other stops may also shift in ranking depending on how their component scores align with the selected weights.

Limitations

- The selection of weights is subjective and may differ depending on stakeholder priorities.

- The dataset contains relatively few observations for some route-stop-direction groups, limiting the reliability and generalizability of individual scores.

- The analysis reflects the available observation period and does not necessarily represent long-term service performance.

- Composite scores can conceal differences between individual reliability dimensions, so component-level metrics should also be examined.

- Adjusting weights changes the evaluation of existing observations; it does not predict future bus performance or simulate changes to actual CTA service.

- The scoring thresholds and reliability categories are project-defined rather than official CTA classifications.

Overall, the interactive reliability model enables sensitivity analysis of CTA bus service quality by allowing users to explore how different operational and passenger-oriented priorities influence the evaluation and ranking of bus stops.

SECTION 6: References

1. Kittelson & Associates et al. (2013). Transit Capacity and Quality of Service Manual, 3rd ed. TCRP Report 165. Transportation Research Board. National Academies Press.

2. Trompet, M., Liu, X., & Graham, D. J. (2011). Development of key performance indicator to compare regularity of service between urban bus operators. Transportation Research Record, 2216, 33–41. TRID.

3. Furth, P. G., & Muller, T. H. J. (2006). Service reliability and hidden waiting time. Transportation Research Record, 1955, 79–87. TRID.

4. Osuna, E. E., & Newell, G. F. (1972). Control strategies for an idealized public transportation system. Transportation Science, 6(1), 52–72. RePEc.

5. Feng, W., & Figliozzi, M. A. (2015). Empirical analysis of bus bunching characteristics based on bus AVL/APC data. 94th Annual Meeting of the Transportation Research Board. PDXScholar.

6. TransitCenter. Your bus is on time. What does that even mean? TransitCenter.

7. Nardo, M., et al. (2008). Handbook on Constructing Composite Indicators: Methodology and User Guide. OECD/JRC. European Commission JRC.