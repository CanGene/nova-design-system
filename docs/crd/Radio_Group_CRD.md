---
id: radio-group
name: Radio group
version: 0.1.1
format: 2
lifecycle: requested
tier: core
composition: composite
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: [radio]
  precedent: []
last_updated: 2026-12-16
---

# CRD: Radio group

---

# 1 · Requirements

## Purpose

Asks one question and offers a short set of answers, of which a person picks exactly one. It
holds its radios together and owns what applies to the whole set: the question, its help, its
error and whether it can be changed.

## Scope

**In scope:** the legend, required marker, help text, error message and the radios as a set,
in every state, on web, Android and iOS.

**Out of scope:**

- A single option, its label, description and states: Radio.
- A long list of options: Select (not in Nova yet).
- Switching a view straight away: Segmented control (not in Nova yet).
- Several choices, or a single yes or no: Checkbox.

## Anatomy

- **Legend**: the question the radios answer.
- **Required marker** *(optional)*: after the legend, when the group must be answered.
- **Help text** *(optional)*: context for the whole set.
- **Radios**: two or more Radio components.
- **Error message** *(optional)*: says what's wrong, shown only in error.

## Functional requirements

* F1: A Radio group has exactly one legend.
* F2: The legend is visible unless the consumer hides it.
* F3: A Radio group holds at least two radios.
* F4: The radios stack, one per line.
* F5: A Radio group has at most one help text.
* F6: The required marker shows only when the group is required.
* F7: At most one radio is checked at a time.
* F8: No radio is checked unless the consumer sets one.
* F9: On web and Android, the help text sits between the legend and the radios.
* F10: On web and Android, the error message sits below the radios.
* F11: On iOS, the radios form a grouped list section with the legend as its header.
* F12: On iOS, the help text and error message form the section's footer, below the radios.

## States

* S1: Default.
* S2: Error: the error message shows, and on web and Android every radio shows its error
  state.
* S3: Read-only: every radio is read-only.
* S4: Disabled: every radio is disabled, and the legend, required marker and help text show as
  disabled.
* [open] S5: A disabled or read-only group never shows the error state.

## Behaviour

* B1: Checking a radio unchecks the radio that was checked before.
* B2: Checking any radio ends the error state.

## Content

* C1: The required marker reads "(Required)".

## Accessibility

* A1: A hidden legend is still announced as the group's name.
* A2: A read-only group sets `aria-readonly="true"`.
* A3: The error is announced once, as focus enters the group, and not again on each radio.
* A4: In a read-only group, arrow keys move focus between the radios without checking any.
* A5: In a read-only group, Tab enters on the checked radio, or on the first radio if none is
  checked.

## Integration

**Composition rules:**

* I1: The group passes its error state to every radio.
* I2: The group passes read-only to every radio.
* I3: The group passes disabled to every radio.
* I4: A radio in a group is never disabled on its own.

**Children:** [Radio](Radio_CRD.md)

**Used in:** forms and settings. No CRDs yet.

## Ruled out

- A legend that's always visible: it repeats a page heading that already asks the question.
- Marking optional groups instead of required ones: Nova marks the groups that must be
  answered, as Carbon and Spectrum do.
- Letting each form choose the marker's wording: mixed conventions across Nova products.
- Radios side by side: breaks down with long labels and on narrow screens.
- One radio always checked: pre-picks for people and hides whether they actually answered.
- The error staying until the form is next checked: people would see an error they've already
  fixed.
- Each radio announcing the error: the same message repeated on every option.
- Announcing the error the moment it appears: it interrupts, and the form owns that
  announcement.
- A read-only group reaching only the checked radio: the other options couldn't be read by
  keyboard.
- Disabling a single radio: leave an unavailable option out of the group instead.
- Nova's own layout on iOS: a hybrid Apple's guidelines don't describe.
- A maximum number of radios: a number that's rarely right for every case. Section 4 advises
  Select for long lists.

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

* 2026-12-14: The legend can be hidden (F2), overruling the Radio precedent that labels are
  always visible (Radio F2): it avoids repeating a heading that already asks the question.
* 2026-12-14: The error is announced once by the group (A3), which settles Radio's open
  statement on its error being visual only.
* 2026-12-14: No single radio can be disabled (I4), the designer's call over the recommendation
  to allow it: leave unavailable options out instead.
* 2026-12-14: On iOS, a native grouped list section (F11, F12), for the same reason as Radio's
  checkmark row: Apple's Human Interface Guidelines.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** one question with a short set of answers that someone should read before
picking one.

**When not to use:**

- Roughly seven or more options: use Select, once Nova has one.
- A choice that switches a view straight away: use Segmented control, once Nova has one.
- Several choices, or a single yes or no: use Checkbox.

**Patterns:**

- Hide the legend only when a heading directly above already asks the same question.
- Leave unavailable options out of the group rather than showing them disabled (I4).
- Pre-check a radio only when it's a sensible answer for most people (F8).

**Content:**

- Legend: the question the options answer, such as "Delivery speed".
- Help text: context for the whole set, such as "You can change this later".

## Gotchas

- A group with fewer than two radios isn't allowed (F3). A lone choice is a Checkbox.

---
