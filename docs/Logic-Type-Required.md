---
title: Form Validation
version: 1.00 (12/23/2026) - first version
---

!!! pied-piper ":bulb: TL;DR - Form Validation: required fields and every error at once"

    Legacy form systems check required fields (some only under a condition), report **every error at once**, and keep a field's stored value when it's left blank. Here each is a one-line rule, not a validation service.

    See it in the sample: [Form Validation](Sample-Form-Validation.md) (a Declaration with Lines and Parties). [Process](Sample-Basic-Process.md) uses `Rule.required` too: Reject needs a reason.

&nbsp;

### Required fields

```python
Rule.required(on=Party, columns=[Party.name, Party.city, Party.country])
Rule.required(on=Party, columns=[Party.state, Party.postal_code],
              when=lambda row: row.country in ('US', 'CA'))
Rule.required(on=Party, any_of=[Party.fax, Party.email], when=lambda row: row.role == 'Importer')
```

- **`columns`:** each must be entered. **`any_of`:** at least one must be.
- **`when`:** a condition, checked on every change while it's true, such as "while Submitted".
- **`zero_is_empty`:** columns where 0 counts as not entered.
- **One message per rule,** naming every empty column: "Party 7: required: city, postal_code".

**Required at a moment is not `nullable=False`.** A form is saved many times before it's complete; `when=` checks it on Submit. Use `nullable=False` for fields required from the first insert.

&nbsp;

### Every error at once

**`collect=True`** reports all failures together, so the user sees every problem, not just the first. It's the default for `Rule.required`, and opt-in for [`Rule.constraint`](Logic-Type-Constraint.md). Failures are raised before commit logic and after-flush events, so nothing is published for a failed Submit.

&nbsp;

### Keep if blank

```python
RuleExtension.keep_old_if_empty(on=Declaration, columns=[Declaration.entry_location])
```

A field sent blank keeps its stored value, as in legacy forms where an untouched field arrives empty.

&nbsp;

### Related

- [Constraints](Logic-Type-Constraint.md): conditions across columns and rows.
- [Transitions (States)](Logic-Type-State.md): "on Submit" is often an action.
