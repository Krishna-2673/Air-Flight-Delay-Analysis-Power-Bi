# 2015 Airline Flight Delay Analysis Report

An interactive Power BI report analyzing 2015 flight performance, punctuality vs. delays and cancellations, delay root causes, airline and airport rankings, and monthly/daily/weekday trends across a multi-page layout[cite: 1, 2, 3, 4, 5, 6].

## Executive Summary & Headline KPIs

Across the full unfiltered view (`All` airlines, airports, and months), the report tracks:

- **Total Flights:** 5.82M across **14** Total Airlines and **319** Total Airports (with **8,609** Available Flights shown on the Airport Analysis view)
- **Flight Status Volume & Share:** **3.64M** On Time Flights (**62.59%**), **2.09M** Delayed Flights (**35.86%**), and **89.88K** Cancelled Flights (**1.54%**)
- **Total Delay & Air Time:** **141.55M** Total Delay and **649M** Total Air Time (with **5bn** Total Distance on Summary)
- **Delay Breakdown Totals:** **45.13M** Airline & Aircraft Delay, **14.34M** Air System Delay, **3.10M** Weather delay, and **0.08M** Security Delay (plus **25.18M** Arrival Delay, **53.72M** Departure Delay, **42.58M** Taxi In Delay, and **92.09M** Taxi Out Delay on Delay Analysis)
- **Key Averages:** **4.41** Average Delay, **42.44** Average Airline & Aircraft Delay, **9.37** Average Departure Delay by Airline, **4.41** Average Arrival Delay by Airline, and **16.07** Average Taxi Out Delay[cite: 1, 2, 3, 5]

## Report Structure & Pages

The top navigation bar provides page switching (`Home`, `Summary`, `Airline Analysis`, `Time Analysis`, `Airport Analysis`, `Delay Analysis`) plus a `Clear all Filters` button, paired on the analytical views with interactive slicers for **Airline Code**, **Airport Code** (or **Origin / Destination Airport**), and **Month Name** (`January`–`December`)[cite: 1, 2, 3, 4, 5, 6].

### 1. Home (`AIR FLIGHT DELAY ANALYSIS REPORT`)
Landing screen featuring title branding, a 3D wireframe aircraft visual, and navigation buttons to jump directly into each analytical view[cite: 4].

![Home Page](home.png)

- **Navigation:** Quick-access buttons for `Home`, `Summary`, `Airline Analysis`, `Time Analysis`, `Airport Analysis`, and `Delay Analysis`
- **Visual:** Title banner (`AIR FLIGHT DELAY ANALYSIS REPORT`) paired with a dark-blue wireframe aircraft graphic over a network mesh[cite: 4]

### 2. Summary (`2015 AIRLINE FLIGHT DELAY ANALYSIS | SUMMARY`)
High-level operational overview combining headline flight and delay KPIs, airline and monthly trends, cancellation reason filters, and cancellation volume breakdowns[cite: 5].

![Summary Page](summary.png)

- **Top KPI & Slicer Strip:** Displays `Total Airlines` (`14`), `Total Airports` (`319`), `Total Flights` (`5.82M`), `On Time Flight` (`3.64M`, `62.59%`), `Delayed Flight` (`2.09M`, `35.86%`), `Cancelled Flights` (`89.88K`, `1.54%`), `Total Air Time` (`649M`), `Total Delay` (`142M`), `Total Distance` (`5bn`), gauge visuals for `Average Distance` and `Average Air Time`, and slicers for `Airline Code`, `Airport Code`, and `Month Name`
- **Flight Analysis by Airline:** Area/line chart comparing `Total Flights`, `On Time Flights`, `Delayed Flights`, and `Cancelled Flights` across airline codes (`WN`, `DL`, `AA`, `OO`, `EV`, `UA`, `MQ`, `B6`, `US`, `AS`, `NK`, `F9`, `HA`, `VX`)
- **Total Flights by Month Name:** Horizontal bar chart tracking monthly flight counts (`January` through `October` visible) alongside an `On Time Flight %` gauge
- **Total Flights by Cancellation Reason:** Interactive `Cancellation Description C...` slicer (`Airline/Carrier`, `National Air System`, `Not Cancelled`, `Security`) paired with a horizontal bar chart showing `Not Cancelled` (`5729.20K`), `Weather` (`48.85K`), `Airline/Carrier` (`25.20K`), `National Air S...` (`15.75K`), and `Security` (`0.02K`)[cite: 5]

### 3. Airline Analysis (`2015 AIRLINE FLIGHT DELAY ANALYSIS | AIRLINE ANALYSIS`)
Carrier-focused view highlighting overall delayed flight metrics, airline delay averages, flight volume by carrier, and decomposition trees for on-time, delayed, and cancelled percentages[cite: 1].

![Airline Analysis Page](airline-analysis.png)

- **Headline & Delay KPIs:** Highlights `Airline & Aircraft Delayed Flights %` (`14.39%`) and `Airline & Aircraft Delayed Flights` (`837K`), alongside gauges for `Average Airline & Aircraft Delay` (`42.44`), `Average Departure Delay by Airline` (`9.37`), and `Average Arrival Delay by Airline` (`4.41`)
- **Flight Analysis by Airline:** Column/line chart comparing `Total Flights`, `On Time Flights`, `Delayed Flights`, and `Cancelled Flights` by `Airline Code`
- **Decomposition Trees by Airline:** Three decomposition trees breaking down `On Time Flight % ...` (`62.59%`, e.g., `Delta Air Lines` `70.92`, `Alaska Airlines` `66.60`, `American Airli...` `63.76`, `United Air Lin...` `62.62`), `Delayed Flight % ...` (`35.86%`, e.g., `Spirit Air Lines` `48.46`, `Frontier Airlin...` `45.30`, `Hawaiian Airli...` `39.57`, `Virgin America` `39.06`), and `Cancelled Flight %...` (`1.54%`, e.g., `American Eac...` `5.10`, `Atlantic Sout...` `2.66`, `US Airways Ir...` `2.05`, `Spirit Air Line...` `1.71`)[cite: 1]

### 4. Time Analysis (`2015 AIRLINE FLIGHT DELAY ANALYSIS | TIME ANALYSIS`)
Temporal breakdown examining flight status trends across months, days of the month (`1`–`31`), days of the week, and stacked delay categories by month[cite: 6].

![Time Analysis Page](time-analysis.png)

- **Flight Analysis by Month:** Combo/clustered visual tracking `Total Flights`, `On Time Flights`, `Delayed Flights`, and `Cancelled Flights` from `Jan` (`0.94M`) through `Dec` (`0.96M`)
- **Flight Analysis by Day:** Line chart showing daily totals across `DAY` (`1` to `31`) for `Total Flights`, `On Time Flights`, `Delayed Flights`, and `Cancelled Flights`
- **Flight Analysis by Day of the Week (High to Low):** Column chart ranking weekdays from highest volume (`Thu` `1.75M`, `Mon` `1.73M`, `Tue` `1.72M`, `Wed` `1.71M`, `Fri` `1.69M`, `Sun` `1.61M`, `Sat` `1.40M`) across all four flight series
- **Delay Type Analysis by Month:** Stacked bar chart across `Month Name` (`January`–`December`) comparing delay types (`Air Syst...`, `Aircraft ...`, `Airline ...`, `Weather ...`, `Security ...`, `Departur...`, `Arrival ...`, `Taxi Out ...`)[cite: 6]

### 5. Airport Analysis (`2015 AIRLINE FLIGHT DELAY ANALYSIS | AIRPORT ANALYSIS`)
Airport-centric view featuring origin and destination airport selectors, available flight counts, and airport-level decomposition trees for on-time, delayed, and cancelled flight percentages[cite: 2].

![Airport Analysis Page](airport-analysis.png)

- **Airport & Carrier Slicers:** Provides `ORIGIN AIRPORT: All` and `DESTINATION Code: All` slicers with a swap button (`⇄`), plus an `AIRLINE: All` slicer and `8609 Available Flights` card
- **Airport Decomposition Trees:** Three decomposition trees analyzing `On Time Flight %...` (`62.59%`), `Delayed Flight %...` (`35.86%`), and `Cancelled Flight %...` (`1.54%`) across airports (`Aberdeen Region...`, `Abilene Regional...`, `Abraham Lincoln...`, `Adak Airport`, `Akron Canton Re...`)[cite: 2]

### 6. Delay Analysis (`2015 AIRLINE FLIGHT DELAY ANALYSIS | DELAY ANALYSIS`)
Deep-dive view into delay totals, category averages, arrival/departure/taxi delays, airline delay trends, and monthly airline & aircraft vs. air system delays[cite: 3].

![Delay Analysis Page](delay-analysis.png)

- **Delay Category Cards & Gauges:** Displays `Total Delay` (`141.55M`), `Airline & Aircraft Delay` (`45.13M`), `Air System Delay` (`14.34M`), `Security Delay` (`0.08M`), `Weather delay` (`3.10M`), `Arrival Delay` (`25.18M`), `Departure Delay` (`53.72M`), `Taxi In Delay` (`42.58M`), and `Taxi OutDelay` (`92.09M`), paired with gauges for `Average Delay` (`4.41`), `Average Airline & Aircraft Delay` (`42.44`), `Average Air System Delay` (`13.48`), `Average Security Delay` (`0.08`), `Average Weather Delay` (`2.92`), `Average Arrival Delay` (`4.41`), `Average Departure Delay` (`9.37`), `Average Taxi In Delay` (`7.43`), and `Average Taxi Out Delay` (`16.07`)
- **Flight Analysis by Airline & Monthly Delay Chart:** Includes `Flight Analysis by Airline` and a column chart tracking `Average Airline & Aircraft Delay by Month` and `Average Air System Delay by Month` across `January`–`December`[cite: 3]

## Data & Modeling Notes (`flights` Table & Measures)

The model centers on the `flights` table (alongside `airlines`, `airports`, and `cancellation_codes` dimensions) with time fields (`MONTH`, `Month Name`, `DAY`, `DAY_OF_WEEK`, `DayOfWeekShort`), routing/airport fields (`AIRLINE`, `ORIGIN_AIRPORT`, `DESTINATION_AIRPORT`, `TAIL_NUMBER`, `Route`), cancellation fields (`CANCELLED`, `CANCELLATION_REASON`, `Cancellation Description Clean`), and numeric/calculated measures:

* **Flight Volume & Status Measures**
  * `Total Flights`, `Available Flights`, `Total Flights by Airline`, `Total Flights by Airport`, `Total Flights by Month`
  * `On Time Flights`, `On Time Flights by Month`, `On Time Flight %`, `On Time Flight % by Airline`, `On Time Flight % by Airport`
  * `Delayed Flights`, `Delayed Flights by Month`, `Delayed Flights Count by Airline`, `Delayed Flight %`, `Delayed Flight % by Airline`, `Delayed Flight % by Airport`, `Delayed Flights % by Airline`
  * `Cancelled Flights`, `Cancelled Flights by Month`, `Cancelled Flight %`, `Cancelled Flight % by Airline`, `Cancelled Flight % by Airport`
* **Delay & Operational Time Measures**
  * `Total Delay`, `Total Delay by Month`, `Average Delay`, `Average Delay by Month`
  * `Airline & Aircraft Delay`, `Airline & Aircraft Delayed Flights`, `Airline & Aircraft Delayed Flights %`, `Total Airline & Aircraft Delay`, `Average Airline & Aircraft Delay`, `Average Airline & Aircraft Delay by Month`, `Airline Delay (min)`, `AIRLINE_DELAY`, `Average Airline Delay`, `Aircraft Delay (min)`
  * `Air System Delay (min)`, `AIR_SYSTEM_DELAY`, `Total Air System Delay`, `Average Air System Delay`, `Average Air System Delay by Month`
  * `Departure Delay (min)`, `DEPARTURE_DELAY`, `Average Departure Delay`, `Average Departure Delay by Airline`, `Average Departure Delay by Month`
  * `Arrival Delay (min)`, `ARRIVAL_DELAY`, `Average Arrival Delay`, `Average Arrival Delay by Airline`, `Average Arrival Delay by Airport`, `Average Arrival Delay by Month`
  * `Taxi In Delay (min)`, `TAXI_IN`, `Average Taxi In Delay`
  * `Taxi Out Delay (min)`, `TAXI_OUT`, `Average Taxi Out Delay`
  * `Security Delay (min)`, `SECURITY_DELAY`, `Average Security Delay`
  * `Average Weather Delay`, `Weather Delay (min)`
  * `Average Late Aircraft Delay`, `LATE_AIRCRAFT_DELAY`
  * `AIR_TIME`, `Total Air Time`, `Average Air Time`, `DEPARTURE_TIME`, `ARRIVAL_TIME`, `SCHEDULED_DEPARTURE`, `SCHEDULED_ARRIVAL`, `SCHEDULED_TIME`, `DISTANCE`, `Total Distance`, `Average Distance`, `DIVERTED`[cite: 1, 2, 3, 7, 8, 9]
