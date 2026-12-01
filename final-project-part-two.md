[Home](./) · [Data Viz Examples](dataviz-examples) · [Critique by Design](critique-by-design) · [Final Project I](final-project-part-one) · [Final Project II](final-project-part-two) · [Final Project III](final-project-part-three)

# Before You Book: Final Project Part II

## Wireframes / storyboards

I developed my Part I sketches into a draft Shorthand story with four Tableau visualizations built from 2025 Pittsburgh flight records. The story opens with a booking decision. You’re flying abroad from Pittsburgh with a tight connection at a U.S. hub. Two itineraries have similar fares and layover lengths. Would you leave at 8 a.m. or 6 p.m.?

The draft starts with all Pittsburgh departures, then narrows to Atlanta and Denver. It ends by returning to the booking decision and asking readers to consider both first-flight reliability and the amount of time they have to connect.

### 1. When to fly

The first chart compares the share of Pittsburgh flights that arrived at least 15 minutes late across four scheduled departure windows. In 2025, **11.6% of morning flights** arrived at least 15 minutes late, compared with **32.8% of evening flights**.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/ArrivalDelaybyDepartureWindow?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Arrival delay rates by departure window for Pittsburgh flights in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;">
</iframe>

The second chart shows cancellation rates by departure window. Evening departures also had the highest cancellation rate. The delay chart uses flights with valid arrival records and excludes cancellations and diversions. The cancellation chart uses all scheduled flights.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/CancellationbyDepartureWindow?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Cancellation rates by departure window for Pittsburgh flights in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;">
</iframe>

### 2. By connection airport

Morning flights from Pittsburgh arrived at least 15 minutes late about 9% of the time on both routes. The evening rates were farther apart. **17.3%** of evening flights to Atlanta arrived late, compared with **39.9%** of evening flights to Denver.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/ArrivalDelaybyRoute?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Share of Pittsburgh flights to Atlanta and Denver arriving at least 15 minutes late, by departure window in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;"
  loading="lazy"
  allowfullscreen>
</iframe>

### 3. Long delays

For travelers with tight connections, the length of a delay matters. I added a chart showing how often flights arrived **at least 60 minutes late**. In Denver, the rate was **3.0% for morning flights** and **19.4% for evening flights**. The gap was smaller in Atlanta, where the rates were **3.2%** and **5.8%**. I used red to draw attention to the evening bars.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/60Delays?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Share of Pittsburgh flights to Atlanta and Denver arriving at least 60 minutes late by departure window in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;"
  loading="lazy"
  allowfullscreen>
</iframe>

### 4. Booking checklist

The story returns to the two itineraries from the opening. If the fares and layovers are similar, I would look at the morning option first, especially when connecting through Denver. The checklist asks readers to compare the departure window, the time available to reach their next gate, and the cancellation history. The data describes the first flight. Whether a passenger makes a connection also depends on the itinerary.


### Additional Part II drafts: Comparing airlines

I explored one more booking question. If two flights leave Pittsburgh around the same time, does the airline matter? I made two draft charts comparing Delta and Southwest on flights to Atlanta (ATL) and Denver (DEN) in 2025. Both charts group flights by departure window and combine the two destinations.

#### Arrival delays by airline

The morning delay rates were similar. **9.6% of Delta flights** and **9.8% of Southwest flights** arrived at least 15 minutes late. The evening gap was wider, at **17.5% for Delta** and **39.4% for Southwest**.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/AirlineArrivalDelayComparison?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Share of Delta and Southwest flights arriving at least 15 minutes late, by departure window, for Pittsburgh flights to Atlanta and Denver combined in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;"
  loading="lazy">
</iframe>

#### Cancellations by airline

The evening comparison changed when I looked at cancellations. Delta canceled **3.0%** of its scheduled evening flights across the two routes, compared with **0.4%** for Southwest.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/AirlineCancellationComparisonDLWN?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Share of scheduled Delta and Southwest flights canceled, by departure window, for Pittsburgh flights to Atlanta and Denver combined in 2025"
  width="100%"
  height="600"
  style="display: block; border: 0;"
  loading="lazy">
</iframe>

These drafts helped me see a limitation. Evening flights to Denver had a higher delay rate than evening flights to Atlanta. Combining the routes makes it hard to tell how much of the airline gap comes from the destinations each airline served.


## User research

### Target audience

My target audience is people who fly abroad from Pittsburgh and connect through a U.S. airport, especially students who compare fares, departure times, and layover lengths when booking. I want readers to see how the first flight can affect a trip with a tight connection.

For this round of testing, I started with two graduate students. My recruitment goal was to hear from people who could relate to the booking decision and who might approach the charts differently. For the third interview, I plan to recruit someone who has booked a connecting international trip from Pittsburgh so I can test the story with someone who has made this decision before.

### Interview script

My goals were to see whether readers understood the delay and cancellation measures, could compare flights within the same route, and could use the charts to make a booking decision. I started with the booking scenario, then asked participants to think aloud as they looked at the draft. The prompts below cover the draft shown during testing, which included a monthly chart and an airline comparison.

| Goal | Questions to ask |
|---|---|
| Understand the starting decision | If these itineraries have similar prices and layovers, which would you choose, and why? |
| Test how readers interpret the first chart | What stands out? What does “15+ minutes late” mean here? |
| Check the route comparison | How does the morning-to-evening difference compare for Atlanta and Denver? Show me where you looked. |
| Check the airline comparison | If you had already picked a morning flight, how would you use this chart to compare airlines? |
| Test the monthly chart | What do you notice in this chart? Is there a line or time of year you would look at more closely? |
| Check the difference between the outcomes | What does the cancellation chart tell you that the delay chart doesn’t? |
| Test whether the story helps with booking | Would you make the same choice now? Which chart influenced you, and what would you still want to know? |

### Interview findings

I interviewed three graduate students about the draft. The table summarizes their feedback by topic. A dash means my notes contain no feedback on that topic.

| Topic | Interview 1 · Graduate student | Interview 2 · Graduate student | Interview 3 · Graduate student with an engineering background |
|---|---|---|---|
| Reading the charts | Suggested highlighting evening departures so they would stand out. | Found the “15+ minutes” threshold easy to miss and suggested adding an average reference line to the route chart. | Found Denver quickly but had to guess which bar included a 6 p.m. flight. Suggested labeling each departure window with its exact hours. |
| Delays and cancellations | Suggested showing delays and cancellations in separate charts. | — | Understood 19.4% as roughly one in five evening flights to Denver arriving at least an hour late. To judge the risk for their own trip, they would also check when their next flight starts boarding. |
| Airline comparison | Wanted to know which airline had the lowest delay rate for morning flights. | Suggested including familiar airlines such as American, Delta, Southwest, and United. | Asked whether the story could compare more airlines. |
| Monthly comparison | Found the colors hard to tell apart and suggested highlighting morning and evening flights. | Suggested highlighting one line and questioned whether the monthly chart repeated an earlier finding. | — |
| Titles and chart types | — | — | Noticed that the chart titles were all questions and that every chart used bars. Asked whether the story could use a wider range of chart types. |
| Booking example | Suggested using a Christmas trip as an example and ending with a booking recommendation. | — | Wanted a more specific example showing how to use the findings when choosing a flight. |

All three participants raised questions about airline choice. The third interview also showed where the story could better support a booking decision. The reader understood the one-in-five figure but still needed two details to apply it to a trip: which departure window included 6 p.m. and how much time remained before the connecting flight began boarding.

## Identified changes for Part III

| Research synthesis | Changes for Part III |
|---|---|
| The “15+ minutes” threshold was easy to miss. | Make the delay threshold prominent in the first chart and define it in the surrounding text. Check that readers can tell the difference between the 15+ and 60+ minute measures. |
| Evening departures needed a clearer visual emphasis. | Use a consistent highlight for evening departures. In the long-delay chart, use red for evening bars and gray for the other windows. |
| The monthly chart was hard to scan, and its role in the story was unclear. | Replace it in the main story with the 60+ minute arrival delay chart for Atlanta and Denver. This gives the reader a comparison that speaks directly to a tight layover. |
| Delay and cancellation answer different questions. | Keep the charts separate. Explain that the delay rate uses valid arrivals and the cancellation rate uses all scheduled flights. |
| Readers wanted an airline comparison they could use. | Use a short callout comparing United and Southwest within the same route and departure window: morning flights from Pittsburgh to Denver. Include the sample sizes so readers can see how many flights are behind each rate. |
| A specific travel scenario could make the recommendation more useful. | Use holiday travel as a booking example and keep the chart estimates based on the full year. I checked December 20–26, 2025, and Denver had only seven valid arrivals in each of the morning and evening windows. |
| One participant suggested a reference line. | Test whether a clearly labeled average helps readers interpret the bars. Keep it if readers understand which flights the benchmark represents. |

## References

- U.S. Bureau of Transportation Statistics. [Reporting Carrier On-Time Performance data and field descriptions](https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ). I used January–December 2025 records for flights departing Pittsburgh International Airport.
- [Final Project Part I](final-project-part-one). Original project outline, initial sketches, and data sources.

## AI acknowledgements

I used ChatGPT to help implement html blocks.
