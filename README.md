Global supply chain pressure and Thailand, 2000–2026

What this project adds: it links the New York Fed's Global Supply Chain Pressure Index (GSCPI) to 59 dated events relevant to Thailand, tests what the index did before and after each one, and presents the results on an interactive page.

Open the interactive page: https://YOUR-USERNAME.github.io/gscpi-thailand/

Question

Which events since 2000 came before or during unusual pressure on global supply chains, and what did they mean for Thai policy and business?

Why it matters

Thailand depends on trade, imported energy and tourism, so disruptions abroad reach it quickly. A global index is useful for policy only if we know what it captures and what it misses.

Main findings

Index figures are my calculations from New York Fed data to November 2026. Tariff rates come from the sources listed on the page.

High pressure is recent. The index stood at 1 or above in 41 months since 2000, and 40 of them fall in 2020 or later.
Most events preceded no unusual change. After 45 of 59 events, the index stayed within its normal range over three months.
Large effects often bypass the index. Of 15 major events assessed in depth, three were followed by an unusual rise: the COVID-19 pandemic, the replacement US tariffs and the Hormuz crisis. The last two began in the same month.
The index does not track Thai exports. Its annual average and Thai export growth have a correlation of −0.04 over 26 years, which is close to none.
Thailand won US tariff parity in 2025 and lost it in 2026. Since July 2026 it pays an extra 12.5%, while Indonesia, Malaysia and Cambodia pay 10%.
Data
Data	Source	Accessed
Global Supply Chain Pressure Index, January 1998 to November 2026	Federal Reserve Bank of New York	21 December 2026
Thai and world GDP growth, export volume growth, inflation, foreign direct investment, exchange rate	World Bank, World Development Indicators	21 December 2026
Event facts and impact figures	Public documents and news reports, listed with links under each event and in the two CSV files	21 December 2026
Method
For each event, take the average index in the 3, 6 and 12 months before the start month and in the same number of months after it. The start month is left out.
Subtract the first average from the second.
Compare that change with every other period since 2000. A change in the top or bottom 10% is called unusual.
Count the other events that began within six months or were already under way. The more there are, the harder it is to link the change to one event.

Check one result in Excel. Open the New York Fed file, where January 1998 is in row 6 and the index is in column B. For the COVID-19 pandemic, enter =AVERAGE(B271:B273)-AVERAGE(B267:B269). The result is about 2.33, as shown on the page.

Limitations
Independent personal project. Please check the original sources before citing.
The study is descriptive. It shows what happened around each event and does not prove cause.
Many events overlap. For 45 of the 59, the risk of linking a change to the wrong event is high.
The index describes the world as a whole and does not measure trade rules, diplomacy or tourism.
The New York Fed revises past values, so later files may give slightly different results.
13 events have a date that is not fully confirmed. Each is marked on the page, with a note on whether the date could change the result.
Policy implications, business directions and passages marked "Author's assessment" are opinion.
Files
File	Content
index.html	The interactive page. It works on its own in any browser.
thailand_events.csv	The 59 events with dates, sources, calculated index changes and written analysis
impact_data.csv	The figures behind the impact assessments, with a source and link for each
How AI was used

AI (Claude, by Anthropic) helped to find sources, draft the text and write the code. I set the question, supplied the index data, chose the scope and directed the revisions. I am responsible for the content.

Credits and reuse
Index: © 2026 Federal Reserve Bank of New York. Content from the New York Fed subject to the Terms of Use at newyorkfed.org. The New York Fed has not reviewed or endorsed this work.
Economic data: World Bank, World Development Indicators, CC BY 4.0.
Typeface: Libre Franklin, SIL Open Font License.

Vorapat Manoonsumrit, December 2026
