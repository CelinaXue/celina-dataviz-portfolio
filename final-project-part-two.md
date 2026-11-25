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

I then zoom in on Atlanta and Denver, the two connection airports in the opening scenario. Their morning delay rates were both around 9%, but the evening rates were **17.3% for Atlanta** and **39.9% for Denver**. The grouped bars let readers compare departure windows within each route using the same scale.

<iframe
  src="https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/ArrivalDelaybyRoute?:embed=yes&amp;:showVizHome=no&amp;:tabs=no"
  title="Arrival delays of 15 minutes or more by departure window for Pittsburgh flights to Atlanta, Denver, and Orlando in 2025"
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

I summarized feedback from two graduate students using anonymous participant labels. The entries below are paraphrases from my interview notes.

| Topic | Interview 1 · Graduate student | Interview 2 · Graduate student | Interview 3 · Pending |
|---|---|---|---|
| Arrival delay threshold | — | The “15+ minutes” threshold blended into the subtitle and was easy to miss. | Pending |
| Departure-time comparison | Suggested highlighting evening departures so readers could spot them faster. | Suggested adding an average reference line to make the comparison easier to interpret. | Pending |
| Monthly chart | Found the colors hard to distinguish and suggested separating or highlighting morning and evening. | Suggested highlighting one line and questioned whether the chart repeated information shown elsewhere. | Pending |
| Airline comparison | Wanted to see which airline had the lowest delay rate for morning flights. | Suggested including familiar carriers such as American, Delta, Southwest, and United. | Pending |
| Delays and cancellations | Suggested showing delays and cancellations in separate charts. | — | Pending |
| Booking scenario | Suggested using Christmas travel as a concrete example and ending with a booking recommendation. | — | Pending |

Both participants wanted the monthly chart to have a clearer focus. One suggested making morning and evening easier to distinguish, while the other questioned whether the chart added enough to the story. Their feedback on the airline comparison led me to look for familiar carriers that readers could compare on the same route and within the same departure window.

In the third interview, I plan to test whether readers can match a flight to its departure window, explain what the 60+ minute delay rate measures, and use the charts to choose between flights with different layover lengths.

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
