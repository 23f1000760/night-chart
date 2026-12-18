# Night Chart: GA6 Q2

This repository contains my submission for the "chart without a CSV" question.

## Files
- report.json: the 12 revenue values (D01 to D12) read from my assigned chart, as whole-dollar integers.
- extract.txt: the steps (and a script) that another agent can follow to repeat the extraction.
- README.md: this file.

## How the values were obtained
The chart page was opened in a browser. The revenue for each date was read from the
page's underlying data (HTML/SVG attributes or tooltips) where possible, and otherwise
calculated from the chart's axis scale.

## Notes
- No sign-in links, tokens or student emails are stored in this repository.
- All three files were published in a single commit.
