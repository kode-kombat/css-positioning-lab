# CSS: Which Box Is in Charge?

Three original, no-install browser experiments from Kode Kombat. Download or clone this repository and open an HTML file in your browser. No packages, build step, external APIs or application credentials are needed.

| Experiment | What to compare |
|---|---|
| [A menu behind another panel](32-css-stacking-context.html) | Child9999 versus sibling2, raising the relevant parent, removing its unnecessary context, and clipping as a separate restriction. Static flex/grid item controls show positioning is not universally required for z-index. |
| [A fixed notification that scrolls](33-css-fixed-transform.html) | The same200px document scroll with an ancestor transform, a huge z-index, transform removal, placement outside that ancestor, and position relative alone. |
| [A child margin moving its parent](34-css-margin-collapse.html) | The same card/heading with40px versus80px top margin, flow-root, top padding/border and column flex layout. Measure parent and child separately. |

Use the labelled controls to reset each experiment. Read the on-page measurements; change one rule at a time. Deliberately incorrect versions are labelled. Example names are ordinary developer labels and require no story knowledge.

Actual native Chrome159 tests covered1440px desktop,390px phone and320px narrow widths (fixed lesson's author proof covered1440/390; the fresh public-repository check also covers320). These are controlled examples, not an exhaustive CSS trigger list, all-browser certification or production overlay implementation. Keep required transforms, intended stacking order, accessibility and layout semantics in view before changing an application.

Companion tutorials and articles: https://kodekombat.com/learn . New scheduled articles appear only with publicly available matching videos. The practice exercises themselves are available now.

Sources: [MDN stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context), [MDN containing block](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Containing_block), [MDN margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing). Original fixtures and prose; creator explanations informed topic research, not copied exercises.

## Practice with an assistant

[Use the topic-specific AI debugging prompts](AI-PROMPTS.md). Supply the stated context, compare the expected diagnosis with the measured result, and use the focused follow-up when a suggestion fails. These are authored prompts and checks, not guaranteed model answers.
