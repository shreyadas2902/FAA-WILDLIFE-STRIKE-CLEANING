# FAA-WILDLIFE-STRIKE-CLEANING
Cleaning 362,937 FAA wildlife strike reports without making anything up

# What Does a Bird Strike Really Cost? Cleaning the FAA Wildlife Strike Database

When a plane hits a bird, someone can file a report with the FAA: a pilot after a bad landing, an airport biologist, an airline safety office. Those reports go back to 1990, and because so many different people fill them in, the file is full of blanks, free text and labels that don't match.

I wanted to find out how messy it really was. My goal was **not a perfect dataset, but one I can defend**: every change explained, every guess tested or flagged, and nothing silently overwritten.

**Data:** [FAA National Wildlife Strike Database](https://wildlife.faa.gov), 362,937 rows and 102 columns, records through 4 December 2026  
**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, RapidFuzz, Quarto

---

## What I wanted the clean data to answer

- Which animals and flight phases are linked to more serious damage?
- How do strikes change by season, and how much of a trend is just who is reporting?
- What can raw counts for airports and airlines actually tell us?

---

## The messes, and what I did about them

**A blank doesn't mean "no damage."** About 35% of damage levels were empty. Reports marked "None" often said "no damage" in the remarks; blank ones rarely did. I kept blank as *unknown*.

**I didn't invent costs.** Only about 1.5% of strikes have a repair cost, and serious strikes are more likely to report one. Filling in zeros or averages would have made up hundreds of thousands of numbers.

**The biggest costs were real.** One $36 million repair bill turned out to be the "Miracle on the Hudson." I flagged extreme values and kept them.

**973 species labels became 19 groups.** Order mattered: a careless rule would file a Fox sparrow with foxes and a Gopher snake with rodents. I tested for cases like these.

**The remarks were worth reading.** Where a report plainly said "no damage," I used it to fill a blank, but only after testing the rule on known cases (99.3% precision). Every filled value is labelled as inferred.

**"ZZZZ" is not an airport.** It was on 13.6% of strikes, often for remains found on a runway. I marked it as unknown and flagged it.

**Similar names aren't the same airline.** Fuzzy matching wanted to pair Southwest with Southeast and UPS with PSA, so I used a short hand-checked list instead.

**Matching rows weren't always duplicates.** Several carcasses found on one day can look identical. I flagged 340 rows and deleted none.

I also removed the names and job titles of the people who filed reports.

---

## Before and after

| | Before | After |
|---|---|---|
| Species | 973 labels | 19 groups |
| Unknown damage | 35.3% | 34.2% |
| "ZZZZ" treated as an airport | about 49,000 rows | 0 |
| Memory use | 621 MB | 278 MB |

---

## What the clean data showed

Among strikes where the outcome is known:

- **Big animals do the damage.** Deer and other large mammals: about 87% of strikes caused damage. Vultures: 60%. Waterfowl: 48%. Swallows and swifts: 1%.
- **En route is the riskiest phase for damage** (about 30%), ahead of climb (16%) and descent (14%).
- **Late summer is busiest.** August has the most reports; January and February the fewest.

---

## What this can't tell you

Strike reporting is voluntary, so these are rates among *reported* strikes, not the true risk of a flight. About 34% of strikes still have no damage level and 40% have no identified species. The species groups are my own, not an official taxonomy.

---

## Run it yourself

1. Download the full workbook from [wildlife.faa.gov](https://wildlife.faa.gov) and save it as `Public.xlsx` next to the `.qmd` file
2. Install [Quarto](https://quarto.org), then the Python packages:
```bash
pip install pandas numpy matplotlib seaborn openpyxl rapidfuzz pyarrow jupyter
quarto install tinytex
```
3. Render it:
```bash
quarto render FAA_Wildlife_Strikes_Data_Cleaning.qmd
```

I used pandas 3.1.2. A newer download of the data will give different counts.

---

## What's in here

```
├── FAA_Wildlife_Strikes_Data_Cleaning.qmd   # Code and reasoning
└── README.md
```

