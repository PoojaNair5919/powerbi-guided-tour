# Guided tour for Power BI (one measure, no bookmarks per step)

An animated tour for any Power BI report page: a spotlight moves from section to section, a speech bubble explains each one, and a progress bar runs along the bottom. Hovering pauses it. It's one DAX measure in the **HTML Content** visual plus two bookmarks, however many steps you add.

![Tour demo](tour_demo.gif)

Made by **Pooja Nair** for *Pulse Check*, runner-up in the Onyx Data #DataDNA November 2026 challenge. Built with the help of AI (Claude). Free to use and adapt; a credit or a tag on LinkedIn is always appreciated: [linkedin.com/in/pooja-nair](https://www.linkedin.com/in/pooja-nair)

**Live preview:** [see the tour play in your browser](https://poojanair5919.github.io/powerbi-guided-tour/preview.html)

## What's in this folder
| File | What it is |
|---|---|
| `Guide_Tour_HTML.dax` | The measure. Paste it, then edit the two blocks marked **EDIT**. |
| `preview.html` | Open in any browser to see the sample tour play. |
| `tour_demo.gif` / `tour_demo.mp4` | The sample tour, recorded. |

## Set it up in 8 steps
1. **Page size.** Format page → Canvas settings → Custom **1920 × 1080**. (Another size works too: set `PageW` and `PageH` in the measure to match.)
2. **Get the visual.** Visualizations pane → **⋯** → Get more visuals → search **HTML Content** → Add.
3. **Add the measure.** Modeling → **New measure** → paste the whole of `Guide_Tour_HTML.dax`. Paste it in the formula bar, not DAX query view.
4. **Edit your steps.** In the `Steps` table, add one row per section: the box to spotlight (`X`, `Y`, `W`, `H`), where the bubble sits (`BX`, `BY`), and the text. To find a section's position, select a visual and go to Format → General → Properties → **Size and position**.
5. **Place the visual.** Add an HTML Content visual, put the measure in **Values**, and set its position to X 0, Y 0, width 1920, height 1080. Turn off the title, background and border, and bring it to the front.
6. **Add a real Close button.** Insert → Buttons → Blank. Place it over the CLOSE label: X 1330, Y 968, width 110, height 42 on a 1920 × 1080 page (in general X = (PageW − 1000) / 2 + 870, Y = PageH − 112). Set its fill to 100% transparent. Group it with the tour visual and call the group **Tour**.
7. **Two bookmarks.** With the Tour group visible, add a bookmark **Tour on**. Hide the group, add **Tour off**. For both bookmarks: untick **Data**, keep **Display**, and choose **Selected visuals** (select the Tour group first, then Update).
8. **Buttons.** Add a **Take the tour** button with Action → Bookmark → *Tour on*. Set the Close button's action to *Tour off*. Save the page with the tour **off**.

Clicking Take the tour again replays it from the start.

## Tips and gotchas
- **Let people choose.** Start with the tour off and offer a button. A tour that opens by itself covers the data, and judges and busy readers want the numbers first.
- **3 to 7 steps** work best. `StepSeconds = 7` gives readers time for two lines of text.
- **Hover pauses the tour**, so the bar tells people to move the mouse off the page.
- **CSS only.** The HTML Content visual doesn't run JavaScript, so everything moves with CSS animations.
- **It doesn't appear in PDF or PowerPoint exports.** The visual doesn't export, which is fine for a tour.
- **Avoid double quotes** in your step text. Use ’ or rephrase.
- **Any locale.** Percentages are written with a dot by hand, so the CSS works even where Power BI uses a decimal comma.
- **While it's visible, the tour visual sits on top**, so the report underneath can't be clicked. Close hides it.
- **Test in Publish to web** (or the Power BI service) as well as Desktop.

## Make it yours
- Change `GuideName` and `Accent` in the settings block.
- Swap the smiley icon in `VAR Icon` for your own SVG (use single quotes inside it).
- Move the control bar with `BarLeft` and `BarTop` if it covers something important.
