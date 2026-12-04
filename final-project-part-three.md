[Home](./) · [Data Viz Examples](dataviz-examples) · [Critique by Design](critique-by-design) · [Final Project I](final-project-part-one) · [Final Project II](final-project-part-two) · [Final Project III](final-project-part-three)

# Before You Book — Final Project Part III

## The final data story

*Before You Book* looks at how departure time, connection airport, and airline affect the reliability of the first flight on a trip from Pittsburgh. The story opens with two itineraries with similar prices and layovers. One leaves at 8 a.m. and the other at 6 p.m. Using 2025 domestic flight records, I show what travelers can check before booking either option.

- [Read the final story on Shorthand](https://carnegiemellon.shorthandstories.com/when-should-we-fly-out-of-pitts/index.html)
- [View the GitHub repository](https://github.com/CelinaXue/celina-dataviz-portfolio)

## Changes made since Part II

In Part I, I used Python and pandas to combine a year of Pittsburgh flight records and sketched a story around a booking decision. In Part II, I built the Tableau charts, drafted the story in Shorthand, and asked graduate students to review it. Their feedback helped me decide which comparisons deserved the most space in the published story. [Part I pitch and data preparation](final-project-part-one) · [Part II draft and interview findings](final-project-part-two#interview-findings)

Two readers found the monthly chart hard to scan, and one questioned whether it added anything to the earlier charts. I left it out of the final story and gave the long-delay comparison a more direct role. The story first shows the overall morning and evening pattern, then compares Atlanta and Denver. I kept both the 15-minute and 60-minute views because they answer different questions. The first shows how often flights were late. The second puts that pattern in the context of a tight layover.

I also brought the two Delta and Southwest draft charts into the final story. The airlines had similar morning delay rates across the two routes combined. In the evening, Southwest flights arrived late more often, while Southwest canceled a smaller share of scheduled flights. I kept the delay and cancellation charts separate so readers could see both results. The rates combine Atlanta and Denver, so the mix of flights each airline operated can affect the comparison. The final checklist asks readers to compare airlines for their own route and departure time.

## The audience

I wrote the story for people flying abroad from Pittsburgh with a connection at a U.S. airport, especially students who weigh price, departure time, and layover length when booking. The opening gives them a decision they can picture before they see any charts. I narrowed the route comparison to Atlanta and Denver so readers could follow the same options from the opening to the checklist.

In the Part II feedback, one reader had to guess which departure window included 6 p.m. The same reader understood the Denver long-delay figure but wanted to know how much time they would have before boarding their next flight. That feedback helped me connect the charts to a decision readers could actually make. I used the 8 a.m. and 6 p.m. flights as examples and ended with three short cards about choosing a departure time, choosing a connection airport, and comparing airlines while allowing enough time to connect.

## Final design decisions

I kept the bar charts because readers needed to compare rates across the same departure windows. In the 60-minute delay chart, I used red to highlight evening departures and gray for the other windows. I also described the Denver evening rate as nearly one in five in the surrounding text, giving readers another way to understand the percentage. At the end, I used illustrated checklist cards to make the recommendations easy to scan.

I added a source and methods note at the end of the story. Delay rates use flights with valid arrival records and exclude cancellations and diversions. Cancellation rates use all scheduled flights. The records track the first flight, so the booking advice focuses on allowing time for a delay. Whether a traveler makes the connection also depends on their itinerary.

## References

- U.S. Department of Transportation, Bureau of Transportation Statistics. *Reporting Carrier On-Time Performance*. I used January through December 2025 records for domestic flights departing Pittsburgh International Airport. [Dataset and field descriptions](https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ)
- I built the charts in Tableau Public and embedded them in the Shorthand story. [Tableau Public workbook](https://public.tableau.com/views/Before_You_Book_PIT_2025_twbx/ArrivalDelaybyDepartureWindow)

## AI acknowledgements

I used ChatGPT to identify potential public data sources and troubleshoot Tableau embeds.

## Final thoughts

The most useful lesson for me was that a reader can understand a chart and still need help applying it. A delay rate becomes more useful when readers can connect it to the departure time on their ticket and the time they have to reach the next gate. If I revisited the story, I would add exact hours to the departure-window labels and test the checklist with someone comparing two real itineraries.
