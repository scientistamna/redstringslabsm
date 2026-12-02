---
number: 19
title: "Case 19: Clean It With Code"
hook: "In Case 7 you cleaned a messy file by hand. Today the cleaning rules are code that anyone can read, check and rerun."
rank: inspector
minutes: 45
tools: "JupyterLite in your browser (no account needed), pandas, the Case 19 notebook and the two Case 7 CSV files"
status: soon   # change to live on publish day
updated: "[date]"
# video: "PASTE_YOUTUBE_VIDEO_ID"
chapters: []
subtitles: []
downloads:
  - label: "Starter notebook (.ipynb)"
    file: "/downloads/red-strings-lab_case19_clean-it-with-code.ipynb"
    note: "Ten steps: load, keep a safe copy, remove doubles, fix labels, clean heights and sleep, compare messy with clean, check against the reference, and a deliberate error. Includes a Plan B cell if the file cannot be seen."
  - label: "Messy survey data (.csv)"
    file: "/downloads/case07_messy.csv"
    note: "The Case 7 survey: 108 made-up rows with typos, doubles and mixed units. No real people."
  - label: "Clean reference (.csv)"
    file: "/downloads/case07_clean-reference.csv"
    note: "Open this only AFTER you have cleaned the messy file yourself. It is for checking your work."
resources: []
decoder: [Duplicate, Mapping, Function, Reproducible, Blank (NaN), Cleaning rule]
challenge: "Change one cleaning rule, for example treat any height over 220 as a typo, and rerun every cell. What changes? Add a comment (starting with #) above each rule saying why you chose it. Then write one honest sentence: which cleaning decision was the hardest, and what could someone disagree with? No personal details."
parentNote: "All data in this case is made up and deliberately messy. Everything runs in the browser and no personal data should ever be loaded. JupyterLite and pandas are open-source tools and need no account."
quiz:
  - q: "The messy file gives an average height of 173.5 and the clean file gives 167.9. The formula on the messy file ran without errors. What does that show?"
    options: ["The messy answer is fine", "A formula can run with no errors and still be wrong when the data is messy", "Python cannot do averages", "The clean file is cheating"]
    answer: 1
    explain: "Metres, typos and text were mixed into the messy column. The code did what it was told, and the answer was still wrong."
  - q: "A height of 1650 cannot be safely repaired. What does the notebook do with it?"
    options: ["Guesses 165", "Deletes the whole student", "Leaves it blank and says so", "Replaces it with the average"]
    answer: 2
    explain: "If you cannot tell what a value should be, leave it blank and say so. Guessing quietly would hide a decision."
  - q: "Your cleaned data has zero mismatches against the reference file. What does that prove?"
    options: ["Your cleaning rules are definitely correct", "You applied the rules consistently, but the reference used the same rules, so it does not prove they are right", "The reference is wrong", "Nothing was cleaned"]
    answer: 1
    explain: "Matching shows consistency, not correctness. Whether a number under 3 is always metres, or 250 is the right cutoff, is a judgement someone could argue with."
---

In Case 7 you cleaned a messy file by hand, clicking through 108 rows. If you made a mistake, you had to find it by eye. With code, you find it by rerunning.

Same made-up survey: typos, doubles and mixed units. This time the cleaning rules are written down as code, so anyone can read them, check them and rerun them. The original stays untouched. You work on a copy.

All data here is made up and deliberately messy.

## Your mission

1. Open the notebook tool and upload the starter notebook, then download `case07_messy.csv` from this page. See Case 17 for how to open JupyterLite and Case 18 for loading files.
2. Drag the messy CSV into the file browser and run the first cell. If your notebook cannot see the file, use the Plan B cell.
3. Make a safety copy called `raw`, then count and remove the doubles.
4. Before you run the heights cell, guess: four columns need cleaning, so which one will be the hardest, and why?
5. Map the labels, clean the heights and the sleep values, and compare the messy answers with the clean ones.
6. Check your work against the reference file, but only after you have cleaned the data yourself.
7. Break it on purpose, then do the challenge.

## What the cleaning does

| Step | What happens |
|---|---|
| Doubles | 108 rows in, 8 exact duplicates, 100 students after removing them |
| Labels | Eleven spellings of four ideas become one word each, with none left unmapped |
| Heights | Letters stripped, metres converted, 3 heights left blank |
| Sleep | Text like `8h` becomes a number, 1 impossible value left blank |

After mapping, travel to school comes out as Bus 44, Car 25, Walk 23 and Bike 8.

<div class="nums"><div><b>108 → 100</b>rows, after 8 doubles</div><div><b>3</b>heights left blank</div><div><b>1</b>sleep value left blank</div></div>

Some values are left blank on purpose. A height over 250 is a typo we cannot safely repair, and sleep over 24 hours cannot happen in one day. The rule is: if you cannot tell what a value should be, leave it blank and say so.

## Messy versus clean

Same question, asked of both versions:

| | Messy | Clean |
|---|---|---|
| Average height | 173.5 | 167.9 |
| Students saying "Yes" to breakfast | 36 | 68 of 100 |

The messy code ran without a single error. It was just wrong.

## Break it on purpose

The notebook tries `int("165 cm")`. You get red text, and the last line says Python cannot read `165 cm` as a whole number, because of the letters. That is what the messy file does to every formula, and it is why the cleaning step exists.

## Check your work

<details>
<summary>Show the reference check</summary>

The reference file `case07_clean-reference.csv` was cleaned with the same rules. Compare your clean table with it, column by column. In the example notebook there are zero mismatches in all five columns: year, height, sleep, breakfast and travel.

Try your own cleaning first. If you get mismatches, look at the rows that differ. That is often where a rule is missing.

</details>

<div class="twist">

**The twist: matching is not proving.** Zero mismatches does not mean the cleaning is correct. The reference was cleaned with the same rules, so all it proves is that you applied them consistently. Whether the rules themselves are right is a different question. Is a number under 3 always metres? Is 250 the right cutoff? Someone could disagree. That is why the rules are written down where anyone can argue with them. Code does not remove your decisions. It makes them visible.

</div>

## Credit

All data on this page is made up and deliberately messy. JupyterLite and pandas are open-source projects. This site is independent and not affiliated with any tool or company mentioned. Terms checked on [date].
