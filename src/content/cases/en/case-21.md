---
number: 21
title: "Case 21: Correlation in Code"
hook: "Ice cream and sunburns moved together at 0.82. Today you find the hidden suspect with a few lines of code."
rank: inspector
minutes: 45
tools: "JupyterLite in your browser (no account needed), pandas, matplotlib, the Case 21 notebook and the two Case 4 CSV files"
status: soon   # change to live on publish day
updated: "[date]"
# video: "PASTE_YOUTUBE_VIDEO_ID"
chapters: []
subtitles: []
downloads:
  - label: "Starter notebook (.ipynb)"
    file: "/downloads/red-strings-lab_case21_correlation-in-code.ipynb"
    note: "Nine steps: load, the suspect, the hidden third variable, partial correlation, the same-weather test, pure chance, all 28 pairs, a heatmap and a deliberate error. Includes a Plan B cell that pastes both datasets in."
  - label: "Town data (.csv)"
    file: "/downloads/case04_town.csv"
    note: "An imaginary seaside town: 30 made-up days of temperature, ice cream sales and sunburn cases."
  - label: "Chance data (.csv)"
    file: "/downloads/case04_chance.csv"
    note: "Eight columns of random numbers made by a computer, 10 rows. Nothing in it is connected to anything."
resources: []
decoder: [Correlation, Partial correlation, Third variable, Data dredging, Heatmap, KeyError]
challenge: "Run the correlation steps on your own data: Case 1, Case 8, or the Case 6 survey. Two numeric columns are enough. Ask the three questions: a third thing, reversed, or chance. Then write one honest sentence: what does your correlation show, and what can it not prove? No personal details."
parentNote: "All data in this case is made up, including the random numbers. Everything runs in the browser and no personal data should ever be loaded. JupyterLite, pandas and matplotlib are open-source tools and need no account."
quiz:
  - q: "Ice cream and sunburns have a correlation of 0.82. With temperature taken out, it drops to 0.07. What does that suggest?"
    options: ["Ice cream causes sunburn", "Hot weather was pushing both up, and the link between them is almost nothing", "Sunburn causes ice cream sales", "The data is wrong"]
    answer: 1
    explain: "Temperature is a third variable. Remove its influence and almost nothing is left of the ice cream and sunburn link."
  - q: "In eight columns of pure random numbers, 4 of the 28 pairs have a correlation above 0.6. What does that tell you?"
    options: ["The random numbers are broken", "With few rows and many pairs to try, something will look real by chance", "Random numbers are secretly connected", "Four is the normal number of real links"]
    answer: 1
    explain: "With only ten rows and 28 pairs to try, strong-looking links turn up in noise. One impressive correlation found after trying many pairs proves little."
  - q: "Why does code make data dredging more dangerous than a spreadsheet?"
    options: ["Code makes up data", "Checking 28 pairs takes one line, so it is effortless to try many and report only the best", "Python cannot calculate correlations", "Spreadsheets are always honest"]
    answer: 1
    explain: "Because trying is effortless, you need more discipline: count how many pairs you tried, and report that number."
---

In Case 4, ice cream and sunburns moved together at 0.82. Then the real suspect showed up. Today you find the same suspect with code.

It is the same made-up town, the same thirty days and the same eight columns of random numbers from Case 4. In the spreadsheet you needed a formula for every number. In Python, one line gives you a whole table. And if you make a mistake, you can rerun it and see.

All data here is made up.

## Your mission

1. Open the notebook tool and upload the starter notebook, then download `case04_town.csv` and `case04_chance.csv` from this page. See Case 17 for how to open JupyterLite and Case 18 for loading files.
2. Drag both CSV files into the file browser and run the first cell. If your notebook cannot see them, use the Plan B cell, which pastes both datasets in.
3. Find the correlation between ice cream sales and sunburn cases, then bring in the hidden suspect: temperature.
4. Before you remove temperature, guess: how much of the 0.82 will be left?
5. Run the partial correlation and the same-weather test.
6. Check all 28 pairs of random columns and see the heatmap.
7. Break it on purpose, then do the challenge.

## The suspect, and the hidden one

| Pair | Correlation |
|---|---|
| Ice cream and sunburn | 0.82 |
| Temperature and ice cream | 0.95 |
| Temperature and sunburn | 0.85 |

Hot days push both up. Ice cream and sunburns never touched each other.

## Take temperature out

Two different ways to ask give the same answer.

| Test | Correlation |
|---|---|
| Partial correlation, temperature removed | 0.07 |
| Coolest 10 days only | 0.11 |
| Hottest 10 days only | 0.10 |

The partial correlation is the link left once temperature's influence is removed. The same-weather test compares days with similar weather. They are different methods, and they agree: the link was never between ice cream and sunburns.

<div class="nums"><div><b>0.82</b>ice cream and sunburn</div><div><b>0.07</b>with temperature removed</div><div><b>4 of 28</b>strong-looking pairs in pure noise</div></div>

## Pure chance

Now eight columns of random numbers, made by a computer, with ten rows. Nothing is connected. Python checks all 28 pairs and sorts them. The strongest is 0.82, between Socks lost and Cat videos watched: as strong as the ice cream link. And it is not alone. In pure random numbers, 4 of the 28 pairs have a correlation above 0.6 in one direction or the other. With only ten rows and 28 pairs to try, something will look real.

## See it

The notebook draws a heatmap of the whole table. In this colour scheme, dark red is a strong positive link and dark blue is a strong negative one. All of it is random numbers. This is why one impressive correlation, found after trying many pairs, proves nothing. It is called data dredging.

## Break it on purpose

The notebook asks for the column `Ice`, with a capital I. You get a red error, and the last line says `KeyError: 'Ice'`. The column is called `ice`, with a small i. Python cares about capital letters. Fix the spelling and it works.

<div class="twist">

**The twist: code makes dredging easy.** In a spreadsheet, checking 28 pairs is painful, so you would probably stop at a few. In Python it takes one line. Code makes dredging effortless, which means you have to be more disciplined, not less. Count how many pairs you tried and report that number. And remember the three questions: a third thing, reversed, or chance.

</div>

## Three questions before you trust a correlation

1. Could a third thing cause both?
2. Could it be reversed?
3. Could it be chance? How many pairs did you try, and how many rows do you have?

## Credit

All data on this page is made up. JupyterLite, pandas and matplotlib are open-source projects. This site is independent and not affiliated with any tool or company mentioned. Terms checked on [date].
