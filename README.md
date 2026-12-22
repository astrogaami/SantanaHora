# Santanahora

**A free, single-file tool that finds the strongest Lagna (rising sign) windows for a planned childbirth, using Vedic astrology (Jyotisha).**

Open one HTML file in any browser. No install, no account, no server. Nothing you type leaves your device, except the optional place-name search.

By **Astrogaami** · www.astrogaami.com

---

## What it is

In many families, parents who already have a medical reason to plan a delivery (a scheduled C-section, for example) like to choose, within the medically safe window, a time that is astrologically supportive.

Doing this by hand means checking the Lagna for every few minutes of a day, across three charts, against a long list of rules. SantanaGati does that scan for you and shows the best windows.

It answers one question: **"Within the dates and times my doctor says are safe, which minutes have the strongest Lagna?"**

## What it does

- **Scans any window.** A 24-hour day, a custom time range, or a whole month. Month view is a calendar that marks the best times for each day.
- **Reads three charts in order.** D1 (the main chart) first, then D9, then D60, so the strongest D1 Lagna leads and the finer charts rank inside it. D1 can be skipped for emergencies.
- **Scores all 12 areas of life (bhavas).** It uses a "let-go" ladder: when no time is perfect, the least important areas are set aside first, in a fixed order, and the 1st (self and body) is never set aside. The result is shown as "N of 12 good".
- **Three strictness levels.** Ideal, Moderate and Relaxed, so you can see how much a time gives up.
- **Family charts (optional).** Add the parents' and siblings' charts to check the baby's Lagna against theirs and avoid times that clash.
- **Longevity tag (optional).** A tag shown after the strongest Lagnas are found. It can be used as a filter, but it never removes the strongest times by itself.
- **Panchanga as information.** Tithi, nakshatra and the Rahu, Yama, Gulika and Abhijit periods are shown as colour-coded notes, but they never change a score.
- **Click anything to see why.** Every score, mark and rule has a tooltip in plain words. You can see the charts and the upcoming Lagnas for any day or slot.
- **Colours mean one thing.** Green is good, red is bad, blue is neutral.

## Who it helps

| You are | How it helps |
|---|---|
| **Parents** | See a few good options inside the doctor's safe window, with a plain reason for each, instead of one unexplained "auspicious time". |
| **Astrologers** | Skip hours of manual Lagna and divisional-chart checking. Show clients the working, and change the strictness to match your school's style. |
| **Researchers and students** | Every rule is written in one config block and every result explains itself, so you can test a rule, change it and compare outcomes. |
| **Developers** | A small, readable, dependency-free codebase you can fork into your own muhurta or timing tools. |

## How to use it

1. Download `SantanaHora.html` and open it in Chrome, Edge, Firefox or Safari.
2. Enter the place and the date range your doctor has approved.
3. Pick a strictness level (Moderate is a good start).
4. Optionally add the family charts.
5. Read the Best, Matrix or Month view. Click a slot to see the charts and the reasons.

## Important: please read

- **This is not medical advice.** The delivery date and time must always be decided by the doctor and the medical team, for the safety of the mother and baby. Use this tool only to choose among times the doctor has already said are safe.
- **Never delay or avoid care to wait for a better time.** In an emergency, medical need always comes first.
- **Astrology is a belief-based tradition.** The scoring rules are one school's research method, not a scientific claim, and no tool can promise an outcome. The tool is a decision aid. It does not predict or guarantee anything about the child.
- Results depend on the correct place, date and time zone. Double-check them.

## What is inside

- One HTML file with its own code and style.
- Planetary positions are computed in the page. The only network request is the optional place-name search.
- The Lagna, divisional chart and ladder logic is separate from the screen code. All the rules sit in one config block near the top of the script.
- The lagna-strength engine descends from the NamaHora engine, and the rules for childbirth sit on top of it.

## Contributing

Ideas and fixes are welcome: bug reports, rule suggestions with a reason, translations (Hindi, Telugu, Tamil and others), and test charts with known results. Please keep changes small and keep rules in the config block, not hardcoded in the screen.

## License

Choose one before publishing. MIT is a simple, common choice. If you want others to share their changes back, GPL-3.0 does that.

## Credits

Built and researched under the pen name **Astrogaami**.
Blessings of the teachers and the tradition: ॥ श्री लक्ष्मीनारायण कटाक्ष सिद्धिरस्तु ॥
