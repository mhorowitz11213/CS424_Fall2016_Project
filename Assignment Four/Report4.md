MATTHEW HOROWITZ
MAHD RAI
KAYA (SHAMBHAWI) SHARMA

ASSIGNMENT FOUR: FINDINGS

SECTION ONE: OVERVIEW OF THE FULL VISUAL ANALYTIC SYSTEM AND BUILD YOUR VISUAL ANALYTIC SYSTEM:

At this point in the project, the group has now produced a unified visual analytic system called "Chicago Bus Reliability, Compare Two Routes". The visualization enables users to interactively examine all routes through a map, use a filter tool to select two routes on all visualizations, and then compare their performance on a variety of metrics, with the user being able to change weighted values in order to rank the bus lines based on the most important metrics for the user.
Specifically, this visual system was created to help answer the following domain questions, first put forth in Assignment One and later refined in Assignment Two:

1) Where and when do buses appear to bunch together?
2) Which locations and routes show larger differences between expected and observed service?
3) Which routes or locations have the greatest observed variation in bus spacing?
4) How accurately does Ventra predict the arrival of the next bus? (Ranking--parameter punctuality weight)

These questions, along with the ability fo rusers to explore CTA bus reliability has been made available through the group's visual analytics system which deploys 6 dynamically connected visualizations, which are examined in further detail below: 

Visalizations: 

1) Title: Chicago CTA Bus Routes
This visualization by default shows all bus lines. You can examine each line, by clicking the line to explore more detail. In addition, you can filter up to two lines at a time using the filters at the bottom of the visual display.
This visual encodings used for this visualization are: 
    Marks:
    (A) Chicago map
    (B) Bus lines
    (C) Bus stops as circles
    Channels:
    (A) Color of bus lines
    (B) Color of stops
    (C) Coordinate system of Chicago map
    (D) Color hue for interactive demographic information (see below)
In terms of interactivity:
    (A) Clicking a line or stop allows users to filter that line
    (B) A tooltip allows users to hover over line and display:
            -Route ID
            -Stop Id
            -CTA Stop ID
            -Intersection/Stop Name
    (C) Furthermore, there is the ability at the bottom of the visualization to overlay demographic data, provided by the City of Chicago called "Census Data - Select socioeconomic indicators in Chicago, 2008-2012" (Assignment Two):
            -Community zone
            -Percent of Housing Crowded
            -Percent of Households below Poverty
            -Percent aged 25+ without a high school diploma
            -Percent Aged Under 18, Over 64 Census Data
            -Per capita income
            -Hardship Index
        Should a user choose to overlay demographic data, the tool tip will also show: Community Area, demographic data, and poverty measure This helps user better visualization the interplay between bus line reliability and poverty, one of the domain questions the visual analytic system aims to answer (see Section Three).
There is also a legend that shows bus lines.

![Figure 1](Screenshots/Fig_1.png)
![Figure 3](Screenshots/Fig_3.png)
![Figure 4](Screenshots/Fig_4.png)


2) Title: Predicted Headways + Exponential Model
This visualization shows the expected expontential distribution of predicted headways allowing users to directly compare two lines. By default it shows lines 8 and 20 but these can be changed using the filter at the bottom of the system.
The purpose of this visualization is to show the probability density of a bus arriving using time on the x axis and likelihood density on the y.
In terms of visual encodings:
    Marks:
    (A) lines showing to selected bus routes
    Channels:
    (A) Colors of the lines
    (B) x, y coordinates
Similar to the previous visual, there is an interactive tooltip that allows users to see the following:
    (A)route
    (B) minutes (binned)
    (C) mean predicted headway
    (D) exponential expected count--a a calculated value that shows the number o headways that are expected in that minute interval (shown in minutes output)
This visual system is designed to answer domain questions regarding headways/bus spacing, allowing users to see on a probability graph when the next bus on a line should be expected to arrive based on the data collected by the group.

![Figure 2](Screenshots/Fig_2.png)
![Figure 5](Screenshots/Fig_5.png)

3) Title: Observed Headway Comparison
This visualization shows minutes on the x axis and number of observations on the y axis, with lines appearing in an x axis (minute bin) at the height (y axis) corresponding to number of observed counts of bus headways within a given minute interval, on a line by line basis. Similar to the previous visual, lines are explored at a time to visual see the differences in bus arrival times. By default, lines 8 and 20 are shown, but using the interactive selector at the bottom of the system allows users to filter different lines.
For visual encodings:
    Marks: 
    (A) lines showing that counts were observed in the requisite (minute, count) bin.
    Channels: 
    (A) x, y coordinates
    (B) colors to differentiate the  lines
Similarly, a legend is provided showing the different bus lines and their colors
This visual is designed to help answer the domain question regarding headway frequency. It helps users visualize the discrete distribution of headways, adding further insights than was displayed in the previous exponetial distribution visual.

![Figure 6](Screenshots/Fig_6.png)
![Figure 7](Screenshots/Fig_7.png)

4) Title: Headway Imbalance and Bunching Dignostic
This visualization displays the interaction between previous bus times, and actual next bus times, as a scatter plot. There is a dotted y=x line indicating that there is no bunching, with the exception of data points on or near the line but near the origin (bunching happens when buses come too early thus are too close to previous buses, or too late and are too close to the next bus). This visualization allows users to compare two lines at a time to see if bunching happens on either line. Similar to the other visuals, By default this graph shows two routes 8 and 20 but like all other visuals, the lines can be changed using the interactive selector at the bottom of the system. This visualization builds on from visual selected for the survey deployed in Assignment Three.
Visual Encodings:
    Marks
    (A) Circles which show individal bus arrival observationss
    Channels:
    (A) the x y coordinate system with the x axis representing previous bus time and the y representing the actual next bus time
    (B) color, each cirle is colored based on bus line.
This visual also supports an interactive tool tip that shows:
    Observed ID --observation number
    Route--Route of Line you hovered over
    Direction
    CTA Stop ID
    Previous gap (min)
    Actual Next gap (min)
    Comments: Displays if there are comments
Legend for all bus lines is displayed to ensure that detecting the two lines can be done with ease of use
The purpose of this visualization is to help users answer any domain questions related to bus bunching

![Figure 8](Screenshots/Fig_8.png)
![Figure 9](Screenshots/Fig_9.png)

5) Title: 10-Minute Headway Target by Stop
This visualization shows the count by line and their associated stops of buses that arrived within the 10 minute target headway that the Chicago Transit Authority set for itself (see Assignment One). The horizontal bar chart denotes each stop/line and each bar splits between green section--the number of buses that met the 10 minute headway--and red section the number of buses that did not meet the headway.
Visual Encodings:
    Marks
    (A) Bars in a bar chart
    Channels
    (A) Green color denotes w/in 10 minutes, red color denotes more than 10 minute delay
    (B) X axis--count; y axis is the bus stop/line
Interactive Tool Tip is also incldued which shows:
     Route/Stop Direction:
     Status--Met target (if you hover over green) Missed target (if you hover over red)
     Number of buses--count if your tool tip is over green met target, red is number missed target
The purpose of this visualization is directly help users answer the question about observed vs expected service, with the expected service referring to the 10 minute headways the CTA promises.
A legend is also provided denoted the meanings behind the colors and lines can be filtered out using the interactive drop down located at the bottom of the system.

![Figure 10](Screenshots/Fig_10.png)
![Figure 11](Screenshots/Fig_11.png)
![Figure 12](Screenshots/Fig_12.png)

    
6) Title: Stop Reliability Ranking--Section Five has greater detail on this visual
This visualization helps users answer all four domain questions, ranking the reliability of bus lines --at a specific stop-- while putting the user in control. The graph is a horizontal bar chart, with an x axis that shows a  that is color coded based on Namely, this  visualization was created to enable the user to change weighted parameters, so that users could increase or decrease the importance of a metric, creating a custom ranking that that allows users to see a ranking based on metrics most important to them. 
Specifically, users are asked to assign a weight to the following metrics:
    -Headway Regularity
    -Punctuality
    -Bus Bunching
    -Passenger wait time
whose weights sum to one and can be dynamically changed by the user. Once changed, the chart auto updates with a new ranking. By default all lines are shown but users can filter using the dynamic filter section at the bottom of the system.
Visual Encodings:
    Marks:
    (1) Bars
    Channels:
    (1) Colors, for routes that are in a high ranking (score greater or equal than 70) given green, greater than or equal to 40 (yellow) and all others red.
    (2) X & Y axis, X is the ranking (see new functionality for discussion of formula), and Y are the individual stops.
    (3) Size of bars which corresponds to rankings
Interactivity:
    (1) Interactive Tool Tip:
        Route Stop and Direction
        CTA Stop ID
        Rank (of all the stops)--ranks the order of the reliablity
        Reliability Score
        Observations--number of buses observed to get this score
        Average actual headway
        Average predicted headway
        Longest actual headway
        Late buses
        Early buses
        On time buses
        Bunched Headways
        Average Delay vs prediction
        Worst Delay
        Headway TCQSM--"Transit Capacity and Quality of Service Manual" 

This visualization also includes a legend showing the scores "High", "Moderate", and "Low".
The purpose of this visualization is to help answer all domain questions while making the answer as customizable to  the user. If users care more about domain question 2--headway--, domain question 4--punctuality--, domain question 3 and 1--bus bunching--, or domain question 4--wait times--, they can change the weight importance for all the elements based on their percieved importance. This makes this visualization particularly strong.

Weight Feature and Formula:
As mentioned, visualization "Stop Reliability Ranking" uses a weight that sums to one. This weight is calculated by 
1) Finding R score which is the weighted average of the imputed weights multiplied by scores (the metric/100) and then divides by the sum of the scores
2) Specific for ontime, there is an extra weight w, which is taking the mean headway times the squared coefficient for the variation of the headway then dividing by two
See below

![Figure 13](Screenshots/Fig_13.png)
![Figure 14](Screenshots/Fig_14.png)

Interactive Controls:
As mentioned, at the bottom of the visualization are the interactive controls. They include:
Route A
Route B, which correspond to the two selected routes
Demographic Measure, which overlays a selected demographic measure onto the the map (Visual Map 1)
Show N Direction
Show S Direction
Show E Direction
Show W Direction, which have radio boxes that can be turned on to show directions in the tooltip
Show all stops in target chart
headway regularity weight
punctuality weight
bus bunching weight
passenger wait time weight, sliders that allow users to decrease or increase importance (see weight feature formula). The bankend ensures that if a slider moves the others agree with the new weight so that the sum of the four weights is always 1

![Figure 15](Screenshots/Fig_15.png)

Multiple Visualization:
This visual analytic system supports six linked interactive visualizations, controlled by the Interactive controls. Each image builds on the next visualization to allow users to both answer all domain questions and explore reliability (see Section Two).

Coordinated Interaction:
By using the interactive controls at the bottom, all visualizations filter similarly, ensuring that a user can compare two lines easily across the multiple visualizations making it easy to answer domain questions and calculate metrics.

Meaningful Interactions:
This visual analytic system selected multiple interactions that make it easier to explore the data:
1) Zooming and panning--the visualizations in this visual system allow for zooming, pan by dragging, and double click to reset
2) Tool Tips, as noted many of the visualizations have a tool tip, which allows users to see specific values without guessing
3) Analytical tools, the stop reliablity ranking supports not only ranking but alos the ability to calculate aggregate values such as mean and median per bus line.
4) Filtering, through either the use of the interactive control or through clicking lines in line graphs or on the map, as well as boxes in box chart graphs to filter out lines of interest.
5) Overlay Filering, allows users to select a variety of demographic data onto the map and can help users the interplay between socioeconomic indicators and bus statistics.
Interactions 3-5 are all calculated on demand, based on user filtering

New Functionality
For this assignment, the group added the ranking chart, visualization 6. This chart is key not only because it allows users to explore reliability based on a weighted importance of the four metrics, headway regularity, punctuality, bus bunching, and passenger wait time, but it also calculates the mean and median values which are displayed via the tool tip. This is key because findings from the survey in Assignment Three showed users struggled to calculate these values when shown Visualization 4, the visualization tested in Assignment Three, especially when there are outliers. From the results of the survey with users, the group wanted to add fields in that calculated these metrics. After discussing this with some participants, rather than put a calculator in Visualization 4, the group decided to add it to Visualization 6, so that visualization 4 remained a simple scatter plot that showed distributions of bus bunching, while Visualization 6 could act not only as an ranking tool, but as a full analytic tool also.

![Figure 13](Screenshots/Fig_13.png)
![Figure 14](Screenshots/Fig_14.png)

Complete interface:
![Figure 16](Screenshots/Fig_16.png)
![Figure 17](Screenshots/Fig_17.png)
![Figure 18](Screenshots/Fig_18.png)

Integrated Interface:
As noted before, there are two main aspects to the visual system that support full integration:
1) All interactivity is fully controlled by the interactive controls at the bottom of the visual system
2) Coherent Layout. When creating the visualization, the group's goal was to not only have six visualizations but to have six visualizations that each answered a specific aspect of the four domain questions, and to be organized in a way that supports users exploring the data, from overview to indepth. In particular, the system has been organized:

(a) Start with higher level overview information. In our system, this is the map visualization, which has been placed at the top so that users start with the visual. The map gives a basic overview of the bus lines and city, and helps connect users to their geographic surrounds in Chicago, in the most intuitive but basic way. It allows users who are familiar with the city to explore bus lines in an environment they understand, while thos unfamiliar with the city can explore bus lines and socioeconomic data to learn more about the city and the geography the bus lines travel through.

(b) At the Next level down on the visualization are Visualizations 2 and 3, the exponential distribution and the observed headway (horizontal bars) visuals. These come next because they begin to introduce metrics of expected next bus time (filtering two lines at a time for direct comparison), and show basic distributions, that do not require heavy observance of the data. They are intended to give users an intial introduction to statistical analysis, namely predicting bus arrivals (exponential) and descriptive stats (Observed Headway).

(c) On the next row, Visualization 4, the Headway Imbalance--x and y axis--previous and next visualization is shown. This adds on to the intial statistical analysis by allowing users to see the interplay between previous and next buses. Introduces users to the idea of comparing two time periods (previous and next), and can filter data. While this visualization does not allow for direct computation, as the group wanted the focus of it to be solely on looking at and gaining insights into distributions, it does introduce the user to comparing distributions that are more complex, as the scatter plot shows individual observations, whereas the previous visualizations showed aggregated data.

(d) Next, the number of buses that meets the 10 minute target is displayed. Up to this point, users are principally using interactivity to filter two routes, and use the zoom, pan, and tool tip to explore descriptive stats. Now, users are able to do the same, but build on from the headway imbalance by exploring all lines (or even filtering to two) to get the best sense of which lines have the best performance. Metrics are introduced, in this case the ten minute target.

(e) Finally the user gets to the bottom of the system and sees visualization 6, the stop reliability ranking. Here the user works with the most sophisticated visualization. Users are able to rank stops based on four metrics. They give their own importance to each, and a such this visualiation is not only the most customizable, but supports the greatest number of hypothesis generation and answer domain questions. In addition, caluclations such as mean and median can be created based on user filtering, thus introducing users to the most interactive visualization in the entire visual analytic system.

Implementation:
The visualizations were coded and can be run through the GitHub version of Curio. Code was written in Vega-Lite, which enabled reusing some of the code from Assignment Three. In particular, this visualization system implemented analytical calculations using Vega-Lite transformations, including:
    Filtering.
    Calculated fields.
    Aggregations.
    Grouping by route, stop, and direction.
    Ranking.
    Conditional color encoding.
    Incorporated geographic data layers for the Chicago city boundary, community areas, and CTA route geometries.
    Used shared parameters to coordinate route and direction filters across the interface.
    Implemented tooltips for observation-level and stop-level details.

Evaluation Driven Refinement:

Along with the inclusion of calculating metrics, the group also added two more refinments to the final visual system:
1) Improving stop-level comparison and interpretability
Assignment Three introduced Visualization 4, "Headway Imbalance and Bunching Diagnostic", but this visualization only supported visualizing the interplay between previous and next arrivals by scatter plot. For this assignment Visualization 5 and 6 were created to allow users to directly see which lines met targets, and had the greatest reliability without the need to interpret a scatter plot. Thus, before this assignment, users could compare counts of buses meeting or missing the target,whereas currently users can compare stops using a multidimensional reliability measure and investigate the factors contributing to their scores.
2) Improving exploration and navigation
In previous iterations of the visuals, users could only filter by route or direction. Now, zooming and panning across the visualizations has been added along with double-click resets. Users are no longer restricted to exploring through filtering and hovering alone, but can also navigate through zoom and panning subsets of the data.


SECTION TWO: INVESTIGATE YOUR DATA AND REPORT FINDINGS

For this section, the group referred back to the original domain questions, and began to work through the visualizations. Specifically the four initial domain questions were revisted:

1) Where and when do buses appear to bunch together?
2) Which locations and routes show larger differences between expected and observed service?
3) Which routes or locations have the greatest observed variation in bus spacing?
4) How accurately does Ventra predict the arrival of the next bus? (Ranking--parameter punctuality weight)

As were the tasks that were formulated during Assignments One and Two:

1) Allowing users to do a direct comparison of lines
2) Allowing users to explore reliability based on four metrics--headway, punctuality, bus bunching, and wait times
3) Allowing users to connect demographic information from map to lines based on metrics to then answer whether or not reliability varies by north south, or east west lines.

These domain questions and tasks were combined to create a final set of research questions for which the group investigated. Namely, the group was interested in better understanding these subset questions:
    
1) Do buses that arrive close to their predicted arrival times necessarily provide regular service intervals for passengers?
2) Are the largest reliability problems in the dataset associated with buses running late, or with buses arriving too close together?
3) Does service reliability remain consistent across different stops and directions on the same bus route?
4) Is there an observable relationship between neighborhood socioeconomic conditions and the reliability of CTA bus service at the stops included in the dataset?


ANALYTICAL PROCESS

Findings from Question One:
In regards to quesion 1, the group decided to examine a few specific stops to see if on time arrivals really indicate regular service, or if there is a high level of bunching. For this quesion, 900 W Taylor was the stop examined. At 900 W Taylor, Route 157 eastbound showed a pronounced bunching pattern even though the observed buses arrived close to their predicted arrival times. The observations show three buses arriving within approximately four minutes, followed by a 20-minute gap. The comments recorded alongside these observations also describe closely spaced buses and a subsequent service gap. Furthermore, stops in the loop at Clark and Washington and LaSalle and Madison corresponding to Route 56 also showed signs of on time arrivals and bunching.

This was investigated using a two step approach.
1) The visual analytic system was employed. Bus lines were filtered, and special attention was paid to visualization 4, as this visual is designed primarily to detect bunching. Route 157 in particular was found to have many observations sitting further away from the y=x dotting line, indicating bunching existed.
2) The raw data was inspected. To confirm the findings, the raw data CSV was inspected, and during that process, comments were read. In particular, it became clear that when exploring the comments that bunching also exists on Rt 56 as well. Returning back to visual 4 in fact confirmed similar findings

![Analytical Question](Screenshots/A1.png)
![Analytical Question](Screenshots/Fig_19.png)
![Analytical Question](Screenshots/Fig_20.png)

Interpretation and Limitations:
This suggests that arrival-time punctuality alone is insufficient to describe passenger-facing service reliability. A bus can arrive close to its predicted time while the spacing between consecutive buses remains highly irregular. The main issue is that while buses observed did arrive on time, when bunching happens subsequent buses may in fact not arrive on time, which can been seen with some of the buses in loop link, 20 and 56. Passengers may therefore experience bunching followed by a longer wait, even when individual arrival-time deviations appear small.

This is what leads to the main limitation. Each of the stops examined had around five-observations at one stop on one route and direction. Therefore, what may have been detected is a pattern in the recorded observations, not a persistent characteristic of Route 157, 20, or 56 throughout its entire service.


Findings From Question Two:
In regards to question 2, some stops and routes do show serious reliabilty issues. Using visualization 6, routes and their associated stops were tested, with equal weights, and the group found that route 66 at Grand and Kingsbury westbound received the lowest reliability score in the current ranking: 16.7 out of 100. Thus this line was inspected, as question two is interested in lines that score poorly in reliability. Looking at bus arrival times, the line showed headways of 0, 1, and 0 minutes, which meant all three fell with the CTA's two minute definiton of bunching, and the chart's two minute threshold. Such pattern was cross verified using Visualization 4, showing data near to x-axis. Finally using the tool tip, comments were checked showing that bunching had been noted. For the lowest rated line, 66, it appears that bunching rather than late arriving buses is a bigger issue for reliability.

Similarly, 146 and 147 which also had low reliability scores, 25 and 30 respectively, were also inspected, using a similar process to route 66. Again, these lines showed that bunching rather than lateness appeared to be a larger determinant for low reliability.

![Analytical Question](Screenshots/A2.png)
![Analytical Question](Screenshots/A2-zoomed.png)

Interpretation and limitations

The results of this inspection illustrates why counting late arrivals alone may miss important service problems. Bunching often does not appear to be an issue for most passenger as buses arive in rapid succession. However when buses arrive in too close to one another it can create an uneven passenger experience, as it can result in subsequent passengers experiencing longer wait times due to uneven arrival spacing, even when some buses are not classified as late.

However, there are a limited number of observations. The stop associated with route 66 has only three observations, while the 146 and 147 have 8 and 9 observations respectively equally divided between south and north headways. A score based on these few observations is highly sensitive to individual events. The score should be treated as an indication of a possible reliability problem requiring further observation, not proof that this stop consistently experiences the worst service. 

Findings From Question Three:
Reliability can differ substantially between stops on the same route. Turning once again to the Reliability Ranking Visualization, Visual 5 and 6, routes were inspected to see if there were heavy variations between reliability when looking at directions, and statistics. For example, route 36 at Broadway and Granville was inspected was inspected and found to have Southbound headways of around 19-21 minutes between buses, with the five recorded headways being 20, 19, 21, 20, and 20 minutes, outside of the 10 minute program the CTA has enacted but still within the -1 to +5 minute range based on Ventra predictions. However, northbound buses showed quite a different reliabilty, with 3–10 minutes between buses, and five recorded headways: 10, 9, 3, 4, and 6 minutes, with two of the five arrivals were more than five minutes early relative to the predicted time. Here the southbound buses showed consistent spacing while northbound buses frequently deviated from predicted arrival times. This suggests that there can be great variation between reliability metrics on the same line, depending on either direction or stop.

![Analytical Question](Screenshots/A3.png)

Limitations:
However, it is important to note that these observations came from different stops in different directions at different time periods. As such, we cannot make firm conclusions at to whether or not bus reliability does vary heavily based on stop or direction without a substantially larger dataset, that can account for direction, stop location, traffic conditions, scheduling, or another factors. Each group also contains only five observations, and thus with more data and more observations collected across comparable times, perhaps a connection can be drawn. For now, more observations would be needed to establish a persistent difference.

Findings From Question Four:
Using the visualization, it appears that yes, there is a concentration of lowest reliability stops concentrated in areas with economic hardship, though it is important to note that it is not consistent across all stops in hardship zones. To investigate this further, the group used Visual 1 and 6. Visual 6 was used to find the lowest ranked buses, using equal weights, while Visual 1's demographic overlay was turned on so that the lowest and highest ranked stops from Visual 6 could be found on the map in Visual 1, and then using the tool tip, socioeconomic indicator hardship scores for the community zone these stops were located in could be examined. Specifically, the group found:
    The lowest-ranked stop, out of 22, Route 66, with a 17 out of 100, at Grand and Kingsbury westbound, is located in a community area with a hardship score of 1.0, which is above the citywide average of 43.9.
    The fifth-lowest stop, out of 22, Route 157, score of 34 out of 100, at Taylor and Halsted westbound, is located in a community area with a hardship score of 15.0, which is below the citywide average.
    The highest-ranked stop, Route 157, with a perfect 100, at 900 W Taylor eastbound, is located in a community area with a hardship score of 15.0, which is also below the citywide average.
    The lowest-ranked stop is located in a community area with a poverty rate of 12.9%, which is below the citywide average of 16.8%. The second-lowest stop is located in a community area with a poverty rate of 20.6%, which is above the citywide average. The highest-ranked stop is located in a community area with a poverty rate of 20.6%, which is also above the citywide average.

![Analytical Question](Screenshots/A4-hardship.png)
![Analytical Question](Screenshots/A4-poverty.png)
![Analytical Question](Screenshots/A4.png)

Limitations:
It is important to note that there are a differences between reliability scores with high and low harship scores. Its is also important to note that there is significant variation in bus stop reliability in the same community area. For example, Route 157 at 900 W Taylor eastbound and westbound are located in the same community area, but they received very different reliability scores. As such, without more data, it cannot be confirmed that there is a clear pattern between the reliability scores and the poverty rate of the community areas, though investigations done by the team show some define probable patterns.

Further Limitations:
Given the time period in which data could be collected, and given the nearly hour and half it takes to collect 5-8 observations, the dataset used in this visual system is still too small. In particular, the group hoped to also look at time patterns, especially given the role rush hour might play, since each bus line selected is part a network that moves passengers into the Loop. Similarly, the group was unable to collect observations from enough lines, and as such domain questions related to demographics, especially reliability differences between NS and EW buses cannot be fully confirmed without greater geographic spread of data points. The data collected and presented up to now is the best most robust dataset that could be collected given logistical constraints on members.

SECTION THREE: DOCUMENT THE EVOLUTION OF YOUR PROJECT
 
 SEPTEMBER:
 In September, the group began work on the project. Looking to visualize data that could have an impact, team members started to look at the big issues facing Chicago. Bus reliability has been in the news for the past few years, with issues relating to ghost buses, poor reliability, and unsteady service being top complaints. WIth this in mind, the team decided to create a visualization that supported the discovery of underlying bus reliability patterns.
 By September 15th, the Group met on Discord chat to discuss some general domain questions, which centered around detecting ghost buses, delays, and headways.
 Between Septembe 21 to 29 each team member collected 8 to 10 pilot samples with data points including bus arrival times, predicted ventra times, and the delta times of previous and next arriving buses. Work was split so that Matt covered buses in the greater downtown area, Kaya covered northside buses, and Mahd covered East West Buses near campus.
 By the last week of September, the domain questions were codified.
 OCTOBER:
 In the first week of October, each team member produced three sketches, half supporting one to two tasks per visualization, and the other half supporting many more tasks. The first report was crafted.
 After submitting the first report, the team met again on Discord and talked about refining questions. More emphasis was placed on differences between North South and East West buses with the understanding that the wealthier north side may be variably different from buses coming from the westside.
 Data collection continued, but only on bus lines that followed a NS or EW trajectory and went into the loop. The team collected data up until late October, just around the time Assignment Two was due; the team recorded 102 records.
 At this time, Matt and Kaya began looking for secondary data to support the map visualization, finding that City of Chicago produced census data worked best for this visualization. 
 Data cleaning then began and was wrapped up by October 18, with any missing values handled so that the data could be put into the intial visualizations created.
 Data exploration was also conducted to determine any skewed or missing data, distributions and measures of uncertainty that might need to be accounted for.
 Finally, visualizations using Vega-Lite were created. The group decided to implement:
     -the map visualization, the exponential distribution visualization, and observed headway comparison visualiztion that were drawn in Assignment One, as these visualizations each focused on different tasks--map for explore, the exponential distributions for quick calculations, and the compare headways for basic calculations.
     -the map visualization with Actual versus predicted graph created in Assignment One. This was created to enable users to accomplish more complex calcuations.
     -headway imbalance and bunching diagnostic, sketched in assignment one, whose purpose was to suport more complex calculations
  And in Vega-Lite these three sketches were iterated into a final system presented in the markdown.
NOVEMBER:
Starting in early November, the group began to empanel a survey to test if interactivity was needed. Pre-pilots were conducted two see if there was a visualization that should be tested and what features could be tested. After this phase it was decided that testing the Compare Headways Dignostic would be the visualization to test interactivity, as the group believed that calculations such as mean values cannot be completed on a static visualization. A pilot was conducted to test the survey and then 11 respondents took it. As noted in report 3, based on results, the team realized that interactivity was not enough and that a calculator of some kind would be needed.
With all these in mind, the final visual system was created, with calculations added to Visual 6.
DECEMBER:
The final codes were done in Curio and the visual system was created.

In addition to the timeline above, this project was done iteratively with thought going into whether or not a component added value to the overall system with a focus on answering the domain questions.

Domain Questions:
In terms of the domain questions, the team's first draft was too broad and too optimistic, especially regarding our ability to cover multiple demographic neighborhoods, and the number of lines that we could. Time to collect data ran on average 1 hour 15 minutes for five observations, though often longer, something the group did not anticipate. As such, domain questions were continuously refined to allign with the data the team was actually able to observe, and the group was able to capture observed points for 4 out of the five original data points, as the time variation was too difficult to observe. Also give the time it took to capture the data, domain questions had to be constrained to lines that head N/S or E/W and go through the downtown area. This ensured that the research could at least convey policy implications for those that need to head into the Loop.

Iterative Design:

In terms of the visualization design, the group started broad. Intially the group did not think about linked visualizations. But as members started to think through the nine original sketches, patterns were detected that enabled us to link them together. As the team changed or removed design choices, members were always looking at whether or not a design added more information, and then starting thinking about layout and whether or not each visualization a user encountered added more information and abilities to explore data, with each subsequent visualization becoming more sophisticated (see section two integrated interface)
Also, as the group iterated through design choices members knew they wanted to capture geographic information because it helps anchor users to the surroundings of chicago, distribution data that helps people understand how bus arrival times are distributed by line, and the interplay between previous and next bus times. Beyond that in the initial stage the group did not know what else to do.
Beyond the survey (Assignment Three) the also spoke with frequent CTA users to see what they would want to see in a visualization. They noted that they wanted direct calculations and the ability to explore the features that were important to them when deciding if a busline has reliability, while also being easy to work with. This led to the final visualization in this system "Stop Reliability Ranking", which answers the largest complaint we found when speaking with survey participants (assignment three) and others the team spoke with.
At every level when including or removing a visualization, the team always though about what contributes new insights. Some of the visualizations, like exploring the city (see Assignment One), did little, and while nice were removed.
Constantly, the team met, and discussed whether or not each visualization met this criteria. During sketching, the team changed marks and channels, along with overall design, using hand sketches, to help guide us to this final visualization.
Finally, journals were read to anchor the research.

SECTION FOUR: DEVELOPMENT PROCESS AND INDIVIDUAL CONTRIBUTIONS

As the project evolved, each team member took ownership of aspect of the project while still working as a team to ensure that the project could come to completion. Throughout the semester the team met twice a week on Discord to discuss the work, talk about what needed to be done, and what was outstanding.
To be efficient, the ownership of the project when as such: 
        (1) Matthew Horowitz--Data Collection, Data Analysis and Jupyter Notebook, data insights, and data research including City of Chicago and Chicago Transit Authority Metrics, preparation and editing report
        (2) Kaya (Shambhawi) Sharma--Data collection, Curio and Vega-Lite coding, writing parts of report, and formatting.
        (3) Mahd Rai-- Data collection
    Coding was done by Matt and Kaya together. While Matt was responsible for data science coding and Kaya for Curio and Vega-Lite, the coding was done while on Discord, so that both could contribute. Matt was responsible for pushing data science code and report markdown to GitHub while Kaya was responsible for pushing visualization code and report markdown to GitHub.
    All three team members worked on iterative designs as a team.
    This can all be verified by clicking the history tab on GitHub and through screenshots:

Assignment One:

![GitHub Screenshot](Screenshots/Fig_23.png)
![GitHub Screenshot](Screenshots/Fig_24.png)
![GitHub Screenshot](Screenshots/Fig_25.png)
![GitHub Screenshot](Screenshots/Fig_26.png)

Assignment Two:

![GitHub Screenshot](Screenshots/Fig_27.png)
![GitHub Screenshot](Screenshots/Fig_28.png)
![GitHub Screenshot](Screenshots/Fig_29.png)
![GitHub Screenshot](Screenshots/Fig_30.png)

Assignment Three:

![GitHub Screenshot](Screenshots/Fig_31.png)
![GitHub Screenshot](Screenshots/Fig_32.png)
![GitHub Screenshot](Screenshots/Fig_33.png)

Assignment Four:

![GitHub Screenshot](Screenshots/Fig_21.png)
![GitHub Screenshot](Screenshots/Fig_22.png)

SECTION FIVE: EXTRA CREDIT--ADVANCED INTERACTIVE ANALYTICS

The interactive advanced analytics used in this visual system comes from Visual 6. This visualization introduces an interactive, weighted reliability model that allows users to investigate how different definitions of bus service quality affect the reliability rankings of Chicago CTA bus stops. The feature addresses the question: How sensitive are bus-stop reliability rankings to different definitions of service quality? As mentioned in Section One, the key aspect to this visualization is that it allows users to control the dimensions of reliablity that are of importance, thus giving users a more custom rankign of reliability. Specifically, the features users can weight include: Headway regularity, based on variability in observed versus predicted headways, On-time performance, based on the proportion of observations within the accepted arrival window, Bus bunching, based on the proportion of observed headways that are not two minutes or less, Passenger waiting time, based on estimated waiting-time inflation caused by irregular headways. These scores are run by 4 interactive range sliders were added using Vega-Lite parameter bindings. Each slider controls the relative importance of one reliability dimension, with these scores normalized between 0-100. And since these weights are normalzied by their sum, users can independly adjust the sliders while the model autmoatically calculates their relative contributions, and the other weights are adjusted as well. Finally these scores are classified as follows: 70 + high level of reliability, 40- 69, moderate level of reliability, less than 40 low level of reliability.

Example of Analytics:
Bunching-focused reliability:

To demonstrate the feature, two analytical scenarios can be compared.

- In the baseline scenario, all four dimensions receive equal importance (25% each).

- In the second scenario, bus bunching receives greater importance: regularity 15%, punctuality 15%, bunching 50%, and passenger waiting time 20%.

This comparison investigates whether stops with frequent bunching receive substantially different reliability ratings when bunching is prioritized. As noted in Section 2, route 66 Grand and Kingsbury (Westbound) provides an example of a poorly performing stop in the baseline analysis, with an overall reliability score of 16.7, largely due to bus bunching. However, this component score does not tell the user enough about how bunching truely affects the reliability at this stop. This is where this Visualization comes into play. It enables users to see how the four metrics contribute to the score, and specifically to isolate bus bunching variable, so that one can see that as in this case, bus bunching is the main contributor to the lower reliability of this stop and route.
Comparing the two scenarios makes it possible to identify stops whose reliability classifications remain consistently poor and stops whose rankings are more sensitive to the selected weights.

Usefulness:

The feature allows users to explore alternative definitions of transit reliability without modifying the underlying observations, simply by changing the weights, and since the weights normalize sum to 100, the other weights will adjust as needed. Thus it exposes trade-offs between different dimensions of service quality that would otherwise be hidden by a single fixed composite score.

It also supports stakeholder-oriented analysis. For example, a passenger-focused assessment may prioritize waiting time, whereas an operational assessment may assign greater importance to bunching and headway regularity.

As such, this visualization feature therefore turns the reliability ranking into an interactive analytical model rather than a static visualization.

Scenario A: Equal weighting (25% each) We assume that all four dimensions of reliability are equally important. The resulting reliability scores and classifications are as follows:

![Scenario A](Screenshots/Scenario_A.png)

Scenario B: Bunching-focused weighting (15%, 15%, 50%, 20%) We assume that bus bunching is the most important dimension of reliability. The resulting reliability scores and classifications are as follows:

![Scenario B](Screenshots/Scenario_B.png)

This comparison shows that Route 66 Grand and Kingsbury (Westbound) remains the lowest-ranked stop in both scenarios, but its score decreases further when bunching is prioritized. Other stops may also shift in ranking depending on how their component scores align with the selected weights.

Limitations:

- The selection of weights is subjective and may differ depending on stakeholder priorities.

- The dataset contains relatively few observations for some route-stop-direction groups, limiting the reliability and generalizability of individual scores.

- The analysis reflects the available observation period and does not necessarily represent long-term service performance.

- Composite scores can conceal differences between individual reliability dimensions, so component-level metrics should also be examined.

- Adjusting weights changes the evaluation of existing observations; it does not predict future bus performance or simulate changes to actual CTA service.

- The scoring thresholds and reliability categories are project-defined rather than official CTA classifications.

Overall, the interactive reliability model enables sensitivity analysis of CTA bus service quality by allowing users to explore how different operational and passenger-oriented priorities influence the evaluation and ranking of bus stops.



 

REFERENCES:

The secondary data comes from: Mobility Database (2026), Available at: https://mobilitydatabase.org/feeds/gtfs/mdb-389 Tuesday September 15 ,2026

https://data.cityofchicago.org/Community-Economic-Development/Socioeconomically-Disadvantaged-Areas/2ui7-wiq8/about_data CITY OF CHICAGO DATA

https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2/about_data Covers up to 2012. This data will be cross checked with news articles. US CENSUS DATA

Kittelson & Associates et al. (2013). Transit Capacity and Quality of Service Manual, 3rd ed. TCRP Report 165. Transportation Research Board. National Academies Press.

Trompet, M., Liu, X., & Graham, D. J. (2011). Development of key performance indicator to compare regularity of service between urban bus operators. Transportation Research Record, 2216, 33–41. TRID.

Furth, P. G., & Muller, T. H. J. (2006). Service reliability and hidden waiting time. Transportation Research Record, 1955, 79–87. TRID.

Osuna, E. E., & Newell, G. F. (1972). Control strategies for an idealized public transportation system. Transportation Science, 6(1), 52–72. RePEc.

Feng, W., & Figliozzi, M. A. (2015). Empirical analysis of bus bunching characteristics based on bus AVL/APC data. 94th Annual Meeting of the Transportation Research Board. PDXScholar.

TransitCenter. Your bus is on time. What does that even mean? TransitCenter.

Nardo, M., et al. (2008). Handbook on Constructing Composite Indicators: Methodology and User Guide. OECD/JRC. European Commission JRC.





