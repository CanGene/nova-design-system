---
id: radio
name: Radio
version: 0.1.2
format: 2
lifecycle: requested
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: [radio-group]
  precedent: []
last_updated: 2026-12-16
---

# CRD: Radio

---

# 1 · Requirements

## Purpose

One option in a set where a person picks exactly one. Radio shows the option and whether it's
the one picked; its Radio group holds the set together.

## Scope

**In scope:** a single option: its control, label and optional description, in every state,
on web, Android and iOS.

**Out of scope:**

- The set of options, its legend, error message, read-only setting and arrow-key movement:
  Radio group.
- Picking several options, or a single yes or no: Checkbox.

## Anatomy

- **Container**: the whole radio. Every part inside it is the click and tap target.
- **Control**: the circle that shows whether the radio is checked. Web and Android only.
- **Indicator**: the dot inside the control when checked. Web and Android only.
- **Label**: names the option.
- **Description** *(optional)*: extra detail, below the label.
- **Checkmark**: on iOS, replaces the control and indicator, at the end of the row.

## Functional requirements

* F1: A radio has exactly one label.
* F2: The label is always visible.
* F3: A radio has at most one description.
* F4: The description sits below the label.
* F5: The label follows the control in reading order.
* F6: The label wraps onto as many lines as it needs and never truncates.
* F7: The description wraps onto as many lines as it needs and never truncates.
* F8: The control aligns with the first line of the label.
* F9: The description contains no links, buttons or other interactive elements.
* F10: On iOS, the radio is a row with the checkmark at its end, and has no control or
  indicator.
* F11: On iOS, the description is the row's subtitle.

## States

* S1: Unchecked: the indicator is hidden.
* S2: Checked: the indicator shows.
* S3: Hover.
* S4: Focus, from the keyboard only.
* S5: Pressed.
* S6: Disabled: the radio can't be checked or focused.
* S7: Read-only: the radio can be focused but can't be checked.
* S8: Error: the control shows that the radio's Radio group is in error.
* S9: S3 to S8 each exist both checked and unchecked.
* S10: A disabled or read-only radio shows no hover or pressed state.
* S11: On iOS, the checkmark shows only when the radio is checked.
* S12: On iOS, the row shows no error state. The Radio group's error message alone shows it.
* S13: On iOS, a read-only radio looks the same as an enabled one.

## Behaviour

* B1: Clicking or tapping anywhere in the container checks the radio.
* B2: Clicking or tapping a checked radio leaves it checked.
* B3: Clicking, tapping or keyboard input never changes the checked state of a read-only
  radio.
* B4: On check, the indicator grows from the centre of the control to full size.
* B5: On uncheck, the indicator shrinks into the centre of the control and disappears.
* B6: Under reduced motion, the indicator appears and disappears with no animation.
* B7: On iOS, the checkmark appears and disappears with no animation.

## Content

Radio owns no copy: the consumer supplies the label and description.

## Accessibility

* A1: A read-only radio stays in the focus order.
* A2: A read-only radio announces its label and its checked state.
* A3: The radio never sets `aria-readonly` itself: its Radio group sets it.
* A4: The error state on the control is visual only. The Radio group's error message is what
  assistive technology announces.
* A5: On iOS, VoiceOver reads a read-only radio's label, description and checked state,
  without the button trait.

## Integration

**Composition rules:**

* I1: A radio is always inside a Radio group.
* I2: The error state comes only from the radio's Radio group.
* I3: The read-only state comes only from the radio's Radio group.
* I4: The disabled state comes only from the radio's Radio group.

**Children:** none. The iOS checkmark is an icon.

**Used in:** [Radio group](Radio_Group_CRD.md)

## Ruled out

- Radio and Radio group as one component: it would stop being basic.
- A hidden or optional label: an easy accessibility gap to fall into.
- A leading icon: competes with the control.
- A size axis: no evidence anyone needs a second size yet.
- The label before the control: no need yet, and it adds an axis and right-to-left checks.
- Truncating the label: hides part of the option someone is choosing.
- Centring the control on wrapped text: it drifts away from the label as text grows.
- A description that doesn't check the radio, so it can hold links: a smaller target, and the
  description feels inert.
- Errors on the Radio group only: a message alone is easy to miss in a long form.
- Read-only shown as plain text: it stops being a radio, and review screens look different
  from the form.
- Read-only built on disabled: keyboard users couldn't reach the answer they're reviewing.
- The same circle radio on iOS: Apple's guidelines have no radio control.
- A token set for Radio alone: checkbox, radio and toggle share one control set.
- Semantic tokens only: Semantic has no hover, pressed or disabled for controls.
- A radio on its own: it can never be unchecked. Checkbox does that job.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-11: The description is an optional part, so consumers needn't squeeze detail into the
  label.
* 2026-12-11: Read-only state (S7), the designer's call over the recommendation to leave it
  out: review screens show a past choice that stays readable and focusable.
* 2026-12-11: Error state on the radio as well as the group (S8), the designer's call over the
  recommendation of group only: more visible.
* 2026-12-11: Read-only is announced by the Radio group (A3): ARIA allows `aria-readonly` on a
  radio group but not on a radio.
* 2026-12-11: The indicator grows in and shrinks out (B4, B5): gentle feedback on a fast tap.
* 2026-12-11: A native checkmark row on iOS (F10), the designer's call over the recommendation
  of one design on every platform: follows Apple's Human Interface Guidelines.
* 2026-12-11: Colours come from the Component token set shared by all controls. Missing states
  are added to it, so one change restyles every control. Each new token is decided at design.
* 2026-12-14: A4 confirmed: the error is announced once, by the Radio group, not on every
  option.
* 2026-12-14: Disabled comes only from the Radio group (I4): an unavailable option is left out
  of the group, not disabled on its own.
* 2026-12-16: On iOS, the row follows native list behaviour (F11, S11, S12, B7), for the same
  reason as the checkmark row. The error shows only in the Radio group's footer, unlike the red
  control on web and Android, because iOS rows have no error pattern.
* 2026-12-16: An iOS read-only row looks enabled and drops the button trait (S13, A5), rather
  than dimming, so review screens read as the answer given, not as unavailable.
* 2026-12-16: S10 confirmed: hover and pressed promise an action that a disabled or read-only
  radio can't take.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** picking exactly one option from a set. Always inside a Radio group.

**When not to use:**

- Several options can be picked: use Checkbox.
- A single yes or no, such as agreeing to terms: use Checkbox.

**Patterns:**

- Review and confirmation screens: show the earlier answer with read-only radios, so it stays
  readable and reachable by keyboard.

**Content:**

- Description: the detail that helps someone choose, such as "Arrives in 3–5 days".

## Gotchas

- A link in the description won't work: a tap anywhere on the radio checks it (F9).
- A radio on its own can never be unchecked (I1).

---
