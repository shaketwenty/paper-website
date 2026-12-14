---
name: paper-website
description: Build or revise an interactive research paper website (论文展示网页), including annotated figures, method and equation details, baseline comparisons, and evidence from multiple editions. Excludes standalone paper summaries and slide decks.
---

# Paper showcase website

## Establish the evidence

- Use the requested edition as the base. When supplementing it from another version, check the added figures against their captions and discussion in that version. Keep the original numbering and experimental settings distinct.
- Use a style prompt for visual direction. Adapt its language, navigation, icons, and metrics to the paper and audience.
- Identify the task, input and output, actual method pipeline, and experiments. Record each figure, equation, quotation, and important claim with its section, original identifier, or printed page. PDF viewer page numbers and printed page numbers can differ.
- Check rendered source pages for every reused figure and for equations whose text extraction loses hats, subscripts, matrix dimensions, or ordering. If text extraction is unavailable or garbled, use an alternate extractor or a readable local text cache to locate passages, then verify them against the PDF before writing affected claims or plots.
- For a baseline's design, consult its original paper. For a reported head-to-head result, cite the study that ran that comparison and name the evaluation setting. Explain what each ablation actually varied and label additional controls as proposals.

## Build or revise

- For a new page, follow the research question through the actual method and experiments. Let the paper determine the steps. Keep the overview scannable.
- Place material by the question it answers. A module's internal diagram and comparison belong near its method step. Evidence about effectiveness usually fits with or just after results, with a link from the relevant step. Follow the user's requested placement.
- For a revision, inspect the current file, active step, figure, and annotation. Preserve working interactions and unrelated content. When moving content, update links and event handlers and check templates and dialogs for stale copies.
- For a local showcase, default to a single HTML file with inline CSS and JavaScript and embedded figures, so it can open directly and offline. Follow the requested framework or destination when specified. Treat publishing as a separate request.
- Consult [website-patterns.md](references/website-patterns.md) for visual styling, annotated figures, module and equation details, comparisons, or interpretation of paired plots. Reuse the page's viewer or integrate the optional [figure viewer](assets/figure-viewer.html).

## Verify the deliverable

- Verify citations, figure labels and legends, equation numbers, and the limits of the reported results. Review rendered pages at desktop and narrow phone widths. Make sure important text stays readable and annotations stay attached to their source regions during resize and zoom.
- Run the actual page, offline for local deliverables. Follow the changed path from its entry point through any tabs, zoom, and return. Check the intended figure and selected state at each step, including keyboard operation and one neighboring state that should stay unchanged.
