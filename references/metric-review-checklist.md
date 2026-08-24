# Metric explanation review checklist

Use the relevant checks; do not force all details into the final tooltip.

## Meaning and object

- Does the explanation state what the metric helps the user understand?
- Is the measured object explicit: channel, product, store, order, inventory, or all channels?
- Is the relationship to the current chart, table, axis, color, or classification explicit?
- Does the field name match the actual rule?

## Time and comparison

- Are the current and comparison periods explicit?
- Is today included?
- Is the period complete or provisional?
- Is the comparison previous period, same calendar dates, same month, or same weekday structure?
- Are years shown when dates could be ambiguous?
- Are promotion days, refunds, cancellations, or other special dates included?

## Calculation and denominator

- Is the numerator and denominator clear?
- Is “all” defined before using share or contribution?
- Does daily average use calendar days, selling days, or days with data?
- Are aggregation direction and unit clear?
- Is the formula necessary for trust, or should it move to a detail layer?

## Units

- Use `%` for rates such as growth, share,同比, or环比.
- Use percentage points or `pp` for a change between two percentages or contribution to an overall rate.
- Explain `pp` at first use.
- Do not describe a vertical amount gap on a chart as a percentage change.
- Keep currency, count, day, and rate formatting consistent.

## Thresholds and visual rules

- Make color and status ranges mutually exclusive and exhaustive.
- Assign boundary values explicitly.
- Keep colors consistent across pages or explain the difference.
- Explain direction, zero line, bar length, dashed lines, shaded areas, and incomplete-period markers.
- If a chart caps or compresses extreme values, retain the true value and explain that only the position is capped.

## Data state

- Distinguish actual, calculated, estimated, provisional, and missing values.
- Display zero as zero; do not use the same symbol for zero and missing.
- Label fallback estimates and describe their impact on downstream results.
- State the data cutoff and refresh time where relevant.

## Cross-page consistency

- Check whether the same label uses a different formula, date, denominator, or promotion treatment elsewhere.
- Surface intentional scope differences before users compare values.
- Distinguish raw totals from adjusted or normalized values in the field label or visible page note.

## Evidence and action boundary

- A share increase does not necessarily mean sales increased.
- A contribution value is not the channel's own growth rate.
- A signal does not establish its cause.
- A decline alone does not prove traffic restriction, pricing failure, or channel transfer.
- Recommend strong actions such as discounting, stopping promotion, clearing inventory, or delisting only when the required business evidence is present.
- Phrase unproven causes as investigation items.

## Tooltip size decision

Keep in the tooltip:

- meaning;
- how to read;
- concise scope or formula;
- a necessary example or exception.

Move outside the tooltip:

- decision-changing data-scope differences;
- long classification systems;
- detailed methodology;
- multi-step operational guidance;
- rules users need constantly while reading the page.
