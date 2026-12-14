# Paper website patterns

## Adapt the visual reference

The reference paper showcase used a warm cream page with a grainy pastel hero. The first line combined a glossy icon and a short action word. A stable second line named the research subject. A curved divider exposed a cream summary strip below. Use this composition when the user asks for the same style or provides a similar reference. One workable starting palette is cream `#fbf6ef`, near-black `#0d0d0c`, with lemon, apricot, sage, and lilac hero states. Let the real paper determine the vocabulary, title, graphics, and evidence used in the summary strip.

- Give the main title a readable static accessible name. Couple any changing gradient, verb, and artwork to a single animation clock. Provide pause and manual selection for persistent loops, honor reduced motion, and pause work in hidden tabs. Keep the title, controls, and summary readable in normal mobile flow.
- Use the original figures as the core artwork below the hero. Keep diagram text legible before zoom. A very wide figure usually benefits from a full-width row, with short commentary below it. Two wide baseline diagrams can stack vertically even on desktop when that makes both readable.
- For the contribution, lead with what changed and why it matters. A short takeaway beside a list of findings and open questions accommodates unequal text lengths. Link each finding to the figure or experiment state that supports it.

## Connect figures and explanations

- **Original figures.** Crop from a readable, high-enough-resolution source and retain relevant legends, axes, and output labels. Write descriptive alt text and show the paper and original figure number. Prefer showing the reported plot to reconstructing it from guessed datapoints.
- **Linked annotations.** Match numbered notes to numbered regions. Let the reader select a note to locate its region. Finalize the crop first, then specify boxes in cropped-image coordinates and convert them to percentages of the actual image wrapper. Recalculate the boxes when the crop changes. When multiple tabs reuse one figure, update the matching callouts for the current step. If a box obscures labels, keep just its number. Scope the change to the selected figure and step in both normal and enlarged views.
- **Adjustable zoom.** Provide fit-to-window, zoom in/out and pan around the real figure. An image should initially fit the viewport, while further zoom makes it possible to inspect small text. Clone the image-plus-overlays wrapper into the view, so the markers scale with the underlying image. Return focus to the trigger on close. Use the optional starter below when a viewer is needed.
- **Shared images.** Store a large embedded image once. Reuse its source with separate annotations for the overview, detail, and comparison. A clean comparison can use the same image without inheriting a highlighted step.

## Explain a module in context

- For a module deep dive, look for a dedicated figure beyond the overview. If available, link it from the matching note with a separate control such as “查看结构图” so the note can still locate the module. Follow the arrows from input to output, including branches, merge points, and the handoff to the next stage. Check ambiguous arrows against equations or prose.
- For “查看原文与公式”, open at the active step. Match short sourced excerpts and numbered equations to the diagram labels. Explain the relevant symbols, shapes, and operations. Distinguish paper notation from explanatory derivations. Native MathML works offline in modern browsers. Let long equations scroll within their own area on narrow screens.
- Match the comparison to its scale. For complete architectures, let a table row or step highlight corresponding regions in both original diagrams. For a single module, a neighboring detail tab can pair the two original module figures. Give each a source label and independent zoom. Stack them when labels get too small, keeping model names next to each explanation.
- Ask the same concrete question of both figures. For example, does each weight apply to a time patch or a channel? What happens after weighting? Which tensor reaches the residual addition through the skip connection? Trace each answer to a labeled path or equation. If a model lacks a corresponding operation, say so and leave that region unmarked.

## Place and interpret experimental evidence

- Keep the setting, metric direction, and takeaway with each plot. A link to a particular experiment should select that state before scrolling to it. If supporting evidence has its own section, use a stable anchor from the relevant method step. Keep the plots and analysis together at that destination.
- When supplementing a conference paper, identify the edition, section, and original figure numbers next to the added material. Distinguish the source of a comparison plot from the model it depicts. For instance, credit a journal study for its plot of a baseline model. Link to the supporting passage and label the page number for the version actually shown.
- For paired plots, verify the legends and settings before sharing a key. Give each figure a short observation, then explain the authors' interpretation and what the evidence supports. For independently fitted t-SNE plots, discuss local mixing or separation within each view. Coordinates across projections cannot establish a change in original-space distance. Use task metrics for prediction gains and controlled ablations for the contribution of a specific component.

## Add the optional figure viewer

If the page needs a viewer, copy [figure-viewer.html](../assets/figure-viewer.html) into the generated page once, near the end of `<body>`. It contains scoped CSS, a native `<dialog>`, and vanilla JavaScript. It expects a trigger with `data-figure-zoom` inside a `<figure>` with a caption and an image. For annotated figures, put the image and annotations together inside `.diagram-art`, with the image filling that wrapper and the annotations absolutely positioned relative to it. The viewer copies the wrapper and classes, so keep annotation styles applicable inside the dialog. Localize the control labels if the page uses another language. The starter delegates clicks so newly rendered figures also work.

```html
<figure>
  <img src="…" alt="Describe the paper figure">
  <figcaption>Paper Fig. 2</figcaption>
  <button type="button" data-figure-zoom>放大</button>
</figure>
```

For an offline single file, inline assets during authoring and leave source citations as optional outbound links. Test the saved HTML with external requests unavailable. Open both a wide architecture figure and a plot, increase zoom past fit, pan, reset, and close. Check later tabs, mobile overflow, and markers in the enlarged view. For a viewer opened over a detail dialog, close it with Escape and confirm that focus returns to the invoking control in the same tab. Then close the detail and check the overview state. If the open in-app tab disallows automatic access to `file:` URLs, verify the actual file in a supported browser and give the user the updated file link.
