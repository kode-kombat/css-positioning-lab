# AI debugging prompts

These authored prompts and evaluation criteria accompany the runnable browser experiments. They are not recorded model responses. Verify suggestions in the local page; no paid AI service is required for the exercises.


## A menu behind another panel

### Use AI to map the stacking-context comparison

Provide the ancestor chain and computed stacking-context properties. Two z-index numbers are not comparable without their context.

When adapting the example to your own code, remove credentials and private data from the evidence you share.

**Prompt**

```text
Chrome 159; ordinary div panels overlap.
.menu-card: position:relative; z-index:1.
Its child .menu: position:absolute; z-index:9999.
.menu-card's sibling is .neighbor:
position:relative; z-index:2.
Neighbor covers menu; overflow:visible.
Map contexts; propose the smallest scoped change.
Predict changing only child z-index to 999999.
Give a before/after browser check.
Keep clipping separate; do not rewrite the page.
```

**What to expect**

A useful answer compares the outer parent context with the neighbor before comparing descendants inside that parent. It should not claim that a larger child value escapes its ancestor’s stacking level.

**Check the suggestion**

Use the fixture’s overlap point and elementFromPoint check before and after changing the intended ancestor. Repeat the negative control with only the child value increased. If the answer jumps to z-index escalation, ask it to identify which two contexts participate in the outer comparison.



## A fixed notification that scrolls

### Use AI to find the containing block of a fixed element

Include ancestor transforms and measured movement during scrolling. Fixed positioning and z-index answer different questions.

When adapting the example to your own code, remove credentials and private data from the evidence you share.

**Prompt**

```text
A .badge uses position:fixed; top:16px; left:16px inside a .panel
with transform:translateZ(0). After a 200px document scroll, the badge
moves with the panel instead of staying at viewport top 16px.
Explain the containing-block relationship. Compare removing the
transform with placing the badge outside that ancestor. Keep the
required positioning behavior explicit; do not just increase z-index.
```

**What to expect**

The answer should connect the transformed ancestor to the badge’s coordinate reference. A portal or DOM move changes ancestry; it should be evaluated against clipping, layering and the intended UI behavior rather than described as a universal repair.

**Check the suggestion**

Compare getBoundingClientRect().top before and after the same scroll in the original and corrected modes. A viewport-relative badge should retain its intended viewport offset. If the response changes fixed to another positioning mode, ask whether that still meets the requirement you supplied.



## A child margin moving its parent

### Use AI to measure where the margin went

Give the assistant both distances: the card relative to an outside marker, and the heading relative to the card.

When adapting the example to your own code, remove credentials and private data from the evidence you share.

**Prompt**

```text
Chrome 159; normal block .card.
No border, padding or new formatting context.
First child h2: margin: 40px 0 0.
Observed outside/inside gaps: 40 / 0.
Goal: card at stage top; 40px inside.
Explain why the card moves with its heading.
Compare flow-root with intentional padding.
Does position: relative alone change this?
Preserve the intended box geometry.
```

**What to expect**

A useful answer distinguishes external spacing from internal spacing and explains why a separating edge or formatting context changes the case. It should not treat position:relative alone as equivalent to flow-root.

**Check the suggestion**

Measure both distances in the fixture and repeat with an 80px heading margin, flow-root, and the relative-position negative control. If the answer hides the symptom with overflow clipping, ask whether clipping is actually part of the card’s intended behavior before applying that change.

