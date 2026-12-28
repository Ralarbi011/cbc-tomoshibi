# 灯 Tomoshibi

Entry for Challenge 2, "Solve What Japan Can't" — Claude Builders Club, University of Ghana.

**The problem.** Bears injured or killed a record 238 people in Japan in the year to March 2026, thirteen fatally. The attacks concentrate in mountain villages that have almost emptied out.

**The idea.** Put a solar lamp, a speaker and a motion sensor in each of the nine million empty houses, and let software make a depopulated valley behave like an inhabited one — so the abandoned houses become the buffer zone that keeps bears out, instead of the unpicked fruit and silence that draws them in.

An interactive page: a night valley you light house by house, then the research behind it.

## Voices

The thirteen houses can each play a short recording. Record them with
`tools/record-voices.html` (Chrome, Edge or Firefox), then drop the files into
`audio/` as `v01`-`v13`. See `audio/README.md`.

Clips are optional: a house without one stays silent, and with no clips at all
the sound button hides itself.

## Backup recording

If the interactive page will not load, `demo.mp4` (41s) is a screen recording of the same thing:
https://ralarbi011.github.io/cbc-tomoshibi/demo.mp4

## Running it

Static, no build step and no dependencies. Open `index.html`, or serve the folder:

```
python -m http.server 8000
```

## Sources

Every figure is cited in the page's Sources section, with the disagreements between sources noted where they exist. The main ones are the 2026 environment white paper, Japan's Ministry of the Environment, the 2023 housing survey from the Ministry of Internal Affairs and Communications, Yamamoto Maki's bear crisis analysis for nippon.com, and Manlick et al., "Fear of humans disrupts trophic interactions that underpin animal-mediated ecosystem functions", *Current Biology* 2026, doi:10.1016/j.cub.2026.04.063.
