---
number: 20
title: "Case 20: Chart It With Code"
hook: "In Case 2 I made a chart lie with one click. Today I make it lie with one line of code, and then I write the code that catches it."
rank: inspector
minutes: 40
tools: "JupyterLite in your browser (no account needed), matplotlib and the Case 20 notebook"
status: soon   # change to live on publish day
updated: "[date]"
# video: "PASTE_YOUTUBE_VIDEO_ID"
chapters: []
subtitles: []
downloads:
  - label: "Starter notebook (.ipynb)"
    file: "/downloads/red-strings-lab_case20_chart-it-with-code.ipynb"
    note: "Seven steps: the data, an honest bar chart, the axis trick, side-by-side charts, an axis checker, a time slice, and a deliberate error. No files to load: the made-up data sits inside the notebook."
resources: []
decoder: [Library, Function, Axis, Axis limit, Slice, Check]
challenge: "Make a chart from your own data, for example from Case 1 or Case 8. Run the axis checker on it. Add a title that says what it is and whether the data is made up. Then write one honest sentence: what does your chart show, and what could someone misread? No personal details."
parentNote: "All data in this case is made up. Everything runs in the browser and no files or personal data are needed. JupyterLite and matplotlib are open-source tools and need no account."
quiz:
  - q: "Brand A has 52 votes and Brand B has 50. The chart's axis starts at 48 and Brand A looks twice as tall. What changed?"
    options: ["The votes", "Only the start of the axis", "The brand names", "The colour"]
    answer: 1
    explain: "The honest size ratio is 1.04, but with the axis at 48 the bars you see are 4 and 2 units tall, a ratio of 2.0. Same data, different axis."
  - q: "Why is a chart made with code easier to check than one made with clicks?"
    options: ["Code is always honest", "Every choice, like the axis start, is written down where anyone can read it", "Code charts are prettier", "Clicks cannot make charts"]
    answer: 1
    explain: "A click leaves no record. Code is a written record that anyone can read, check and argue with."
  - q: "The axis checker says OK. Does that mean the chart is honest?"
    options: ["Yes, completely", "No: it only catches one trick, and it cannot catch a cherry-picked slice or a missing label", "Only if the chart is blue", "Only on bar charts with four bars"]
    answer: 1
    explain: "Code does what you tell it, including the lie. A checker catches one kind of trick. You still have to ask what is not in the picture."
---

In Case 2 you saw a chart lie with one click. Today it lies with one line of code. Then you write code that catches it.

It is the same made-up phone-brand votes as Case 2. Why redo it in code? Because a click leaves no record, and code does. Every choice on a chart is a line you can read, check and argue with. The tool is matplotlib, a charting library, running in your browser.

All data here is made up.

## Your mission

1. Open the notebook tool and upload the starter notebook (see Case 17 for how to open JupyterLite). The notebook needs no files, because the data sits in two small lists inside it.
2. Run each cell in order with Shift+Enter. Check that the charts appear below each cell.
3. Look at the honest bar chart. Find the line that sets the vertical axis. That is a choice, and it is written down.
4. Before you change anything, guess: can changing one number make Brand A look twice as big as Brand B?
5. Run the axis trick, then run the checker on both charts.
6. Compare the full year with the March to June slice.
7. Break it on purpose, then do the challenge.

## The honest chart

Four brands, 151 votes in total. The axis runs from 0 to 60, and that choice is a line you can read in the code.

| Brand | Votes |
|---|---|
| Brand A | 52 |
| Brand B | 50 |
| Brand C | 31 |
| Brand D | 18 |

Brand A has 52 and Brand B has 50. Nearly the same height. That is the honest picture: it is basically a tie.

## The trick: change one number

Now start the axis at 48 instead of 0. Same data. The honest size ratio of Brand A to Brand B is 1.04. The ratio you see with the axis at 48 is 2.0. Twice as tall, from one number.

<div class="nums"><div><b>1.04</b>honest size ratio, A to B</div><div><b>2.0</b>ratio you see with the axis at 48</div><div><b>151</b>votes in total</div></div>

In a click-based tool the trick hides in a menu. In code, the line that did it is on the screen.

## Let code catch the lie

The notebook has a small function, `check_bar_axis`, that reads a bar chart's axis and warns you if it does not start at zero. On the honest chart it says OK. On the tricky chart it warns that the axis starts at 48. A chart can be checked, not just admired.

## Time: the whole story versus a slice

Brand A over twelve months rises, peaks in June and falls.

| Slice | Change in Brand A |
|---|---|
| March to June only | +44% |
| January to December | −40% |

Same line, different slice. The code that makes the slice is one short piece of text. Always ask what is not in the picture.

## Break it on purpose

The notebook tries to draw a bar chart from two lists of different lengths: four brands and only three vote counts. You get a red error, and the last line says the two do not match, 4 items against 3. The exact wording depends on your matplotlib version, so read yours. Fix the slice and the chart draws.

<div class="twist">

**The twist: code does not make charts honest.** Code does exactly what you tell it, including the lie. The axis checker only catches one trick. It cannot catch a cherry-picked slice or a missing label. What code gives you is a record. Anyone can read what you did and call you out. That is what makes a chart trustworthy: not that you used Python, but that you showed your work.

</div>

## Credit

All data on this page is made up. JupyterLite and matplotlib are open-source projects. This site is independent and not affiliated with any tool or company mentioned. Terms checked on [date].
