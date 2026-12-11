---
title: Sample_Basic_States
do_process_code_block_titles: True
version: 1.02 (12/10/2026) - Appendix - Work In Progress
         1.01 (12/10/2026) - the prompt verbatim, the transition rows, Rule.state, state diagrams and screenshots, from the first complete build
         1.00 (12/9/2026) - first version, written before the first complete build
source: docs/Sample-Basic-States.md
Propagation: see api_logic_server_cli/sample_mgr/create_readme.py
---
<style>
  .md-typeset h1,
  .md-content__button {
    display: none;
  }
</style>

!!! pied-piper ":bulb: TL;DR - States: an Order Moves Through Steps, by Actions"

    **What it is:** the basic demo (Customers, Orders, Items, Products), where an Order now moves through states (Started, Discount Review, Submitted, Shipped) by **actions**: buttons such as Submit, Approve Discount and Ship.

    **How it's created:** from a short prompt that names the states and the actions, not the tables. The system recognizes the states and adds them to the schema.

    **The basic value:** the user (or a program) *proposes* a new state; the system checks it against the old state and any conditions, and rejects what is not a valid change. Actions, buttons and computed next states build on that.

    **What to learn from it:** a state change is just another update, so the same rules govern it on every path: the Admin App, the API, a message.

&nbsp;

## Overview

Many documents are edited for a while, then something makes them count: submit, approve, ship. This sample shows that
pattern with an Order, in two independent states:

- **Fulfillment:** Started → (Discount Review) → Submitted → Shipped, or Cancelled.
- **Payment:** Unpaid → Invoiced → Paid.

Every change of state is **validated**: the rules compare the proposed new state with the old one, and with any
conditions, and reject a change that is not allowed. There are two ways to propose one:

- **Set the state** (the basic form): a change from Started to Submitted is accepted only if there is such a transition.
- **Press an action** (this sample's main form): the user names what they want to do (Submit), and the rules compute the
  next state, which can depend on the data.

Either way, the same transitions govern it.

&nbsp;

## What it shows

| Concept | In this sample |
|---|---|
| **Validated state changes** | A proposed new state is checked against the old state and the conditions; an invalid change is rejected, on every path |
| **States in the model** | The states and the transitions between them become tables, so they can be read, browsed and changed like any other data |
| **Actions** | Submit, Approve Discount, Reject Discount, Ship, Cancel, Invoice, Pay |
| **Computed next state** | Submit goes to Discount Review when the Order has more than 10 units of green Products, otherwise to Submitted |
| **Checks on an action** | Submit needs at least one Item; Ship needs the Order to be Paid; only a manager may approve a discount |
| **Values set by an action** | When it was submitted; who approved the discount, and when |
| **An action feeds the rules** | Approving the discount changes Item amounts, so the Order total, the customer's balance and the credit check all re-derive |
| **What holds in a state** | Once Submitted, the Order and its Items cannot be edited, except by the actions |
| **Two states on one row** | Fulfillment and payment, with checks across them (can't ship until paid) |
| **Messaging** | Shipped Orders are published to Kafka |

&nbsp;

## The requirements

This is the prompt, verbatim: [`samples/prompts/basic_demo_states.prompt`](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/prompts/basic_demo_states.prompt){:target="_blank" rel="noopener"}. Lines starting with `//` are notes for the reader, not requirements.

```text title="basic_demo_states.prompt"
// Executable Requirements - basic_demo_states: an Order moves through states, by actions (buttons)

// Paste this entire text into your Coding Assistant
// Or, paste just this: Create basic_demo_states from samples/prompts/basic_demo_states.prompt

// The requirements name the states and actions; they do not design the tables.
// Recognizing the states, and adding them to the schema, is part of what this sample shows.
// The process heading groups the logic: expect logic/logic_discovery/order_to_cash/, with the use cases beneath it.
// Deliberate conflict, for testing: Check Credit 4 (Item amount) vs Approve Discount (green Items get 10% off).
//   Resolution, once we have seen what a build does with it:
//     Check Credit 4:   The Item amount is the quantity * unit_price, less the Item's discount percent
//     Approve Discount: ... and its green Items get a discount percent of 10.
//   The transition sets an input (discount percent); the existing formula derives the amount.

Create basic_demo_states from samples/dbs/basic_demo.sqlite, and add security.

Process: Order to Cash

On Placing Orders, Check Credit
    1. The Customer's balance is less than the credit limit
    2. The Customer's balance is the sum of the unshipped, not Cancelled, Order amount_total
    3. The Order's amount_total is the sum of the Item amount
    4. The Item amount is the quantity * unit_price
    5. The Item unit_price is copied from the Product unit_price

Order Fulfillment: an Order moves through fulfillment states, by actions (buttons on the Order form)
    1. A new Order is Started.
    2. Submit: a Started Order goes to Discount Review if it has more than 10 units of green Products, otherwise to Submitted.
       The Order must have at least one Item. Record when it was submitted.
    3. Approve Discount: a Discount Review Order goes to Submitted, and its green Items get a 10% discount.
       Only a manager may approve. Record who approved it (the user name) and when.
    4. Reject Discount: a Discount Review Order goes to Submitted, at full price. Only a manager may reject.
    5. Ship: a Submitted Order goes to Shipped, and sets date_shipped. It must be Paid first.
    6. Cancel: a Started, Discount Review or Submitted Order goes to Cancelled.
    7. Once Submitted, the Order and its Items cannot be changed, except by these actions.

Order Payment: an Order moves through payment states, by actions (buttons on the Order form)
    1. A new Order is Unpaid.
    2. Invoice: an Unpaid Order goes to Invoiced. It must be Submitted (fulfillment) first.
    3. Pay: an Invoiced Order goes to Paid.

Use case: App Integration
    1. Publish the Order to Kafka topic 'order_shipping' when it is Shipped.
```

The prompt has a deliberate conflict, to show that the AI asks rather than guesses: Check Credit says the Item amount
is quantity * unit_price, and Approve Discount changes it. Expect the build to ask how to resolve it. (The first
build asked, and recommended the resolution in the `//` note: a discount percent on the Item, which the amount
formula reads.)

&nbsp;

## The basic value: a proposed state is validated

Start with the simplest use, shown on a variation of this sample's payment states, without actions. A user, a program or an agent **proposes** a new state, by setting the column:

```
PATCH /api/Order/6   {"payment_status": "Paid"}
```

The system checks the proposal against the Order's **old** state and the **conditions**, and either accepts it or
rejects the whole transaction. The valid changes are rows of a table (from, to, and an optional condition), so they
are data you can read, browse and change:

| from | to | condition |
|---|---|---|
| (new) | Unpaid | |
| Unpaid | Invoiced | |
| Invoiced | Paid | |

A proposal with no matching row is rejected, with the reason: `payment_status cannot change from Unpaid to Paid`. A
new row can only start in an initial state. A condition makes a row apply only when it holds: add the name
`submitted` to the Unpaid → Invoiced row, and the change is accepted only for an Order that is Submitted.

This is the same `Rule.state`, with transition rows that have **no action**. It needs no buttons and no extra code, and
it is enforced wherever the update comes from: the Admin App, the API, a message, an AI agent.

**Actions** build on this. When the user should say *what to do* rather than *where to go*, the transition rows
carry an action, and the next state can be computed (Submit goes to Discount Review or to Submitted, depending on the
data). The rest of this page shows that form, since it is the richer one. In this sample every change has an action,
so a bare state change is rejected with a hint (`fulfillment_status cannot change from Submitted to Started (use the
action ...)`).

&nbsp;

## The states, as data

The build turns each state into two tables: the **states**, and the **transitions** between them. The Order's
`fulfillment_status` is a foreign key to the states table, so it can't hold a state that doesn't exist, and the Admin
App shows it as a lookup. A transition row is (from, action, to, condition):

| from | action | to | condition |
|---|---|---|---|
| | | Started | |
| Started | submit | Discount Review | green |
| Started | submit | Submitted | |
| Discount Review | approve_discount | Submitted | |
| Discount Review | reject_discount | Submitted | |
| Submitted | ship | Shipped | |
| Started | cancel | Cancelled | |
| Discount Review | cancel | Cancelled | |
| Submitted | cancel | Cancelled | |

&nbsp;

How to read the rows:

- **No "from"** marks the initial state: a new Order is Started.
- **Two rows for (Started, submit)** route the action: the row with a condition is tried first, then the one without.
- **A condition is a name.** The rule defines what it means (below). It only chooses between routes: an Order whose
  green units pass 10 does not move by itself; the condition is read when someone presses Submit.

Payment has its own three rows: (none → Unpaid), (Unpaid, invoice → Invoiced), (Invoiced, pay → Paid).

The transitions are ordinary data, so the Admin App shows them:

![Fulfillment transitions in the Admin App](images/transitions/fulfillment-transitions.jpg)

&nbsp;

## One rule per state

Each state is declared by one rule, `Rule.state` (LogicBank 1.35):

```python title="logic/logic_discovery/order_to_cash/order_fulfillment.py"
Rule.state(column=models.Order.fulfillment_status, action="fulfillment_action", transitions=models.FulfillmentTransition,
           conditions={"green": lambda row, logic_row: row.green_quantity > models.SysConfig.current(logic_row.session).discount_review_quantity})
```

```python title="logic/logic_discovery/order_to_cash/order_payment.py"
Rule.state(column=models.Order.payment_status, action="payment_action", transitions=models.PaymentTransition)
```

&nbsp;

What the rule does, on every path (Admin App, API, message):

- **An action is an update.** A button sets `fulfillment_action` (not a stored column); the rule finds the
  transition from the current state, and sets the new state.
- **A state change needs a transition.** An action with no transition from the current state is rejected, and so is setting
  the state directly ("fulfillment_status cannot change from Submitted to Started").
- **A new Order starts in the initial state.**

The rest of the requirements are ordinary rules that read the action or the state: Submit needs an Item, a manager
approves, Ship needs Paid, the lock once Submitted. Before `Rule.state`, the same build hand-coded the state machine
in about 250 lines of Python; with it, both files together are about 120.

&nbsp;

## The generated code

The build wrote the rest of the requirements as ordinary rules and small functions, in
`logic/logic_discovery/order_to_cash/`. Each file opens with its requirements, verbatim, as its docstring. Here is
the fulfillment file after that (the imports are omitted):

```python title="logic/logic_discovery/order_to_cash/order_fulfillment.py"
def _current_user_is_manager() -> bool:
    """True only if a request user exists and holds the manager role; no user -> False."""
    try:
        from security.system.authorization import Security   # import here: logic loads before security
        return Security.current_user_has_role('manager')
    except Exception:
        return False        # no request / no signed-in user: not a manager, so the rule is enforced


def _current_user_name() -> str:
    """The signed-in user's name (security off, or no request: 'public')."""
    try:
        from security.system.authorization import Security
        from config.config import Config
        if not Config.SECURITY_ENABLED:
            return 'public'
        user = Security.current_user()
        name = getattr(user, 'name', None)          # Keycloak: preferred_username; SQL provider: the User row
        return name if isinstance(name, str) and name else str(user.id)
    except Exception:
        return 'public'


def _record_submit(row: models.Order, old_row: models.Order, logic_row):
    """Order event: on Submit, records when the Order was submitted (submitted_on)."""
    row.submitted_on = datetime.datetime.now()


def _approve_discount(row: models.Order, old_row: models.Order, logic_row):
    """Order event: on Approve Discount, marks the discount approved (green Items' discount_percent re-derives)
    and records who approved it, and when."""
    row.discount_approved = True
    row.approved_by = _current_user_name()
    row.approved_on = datetime.datetime.now()


def _set_date_shipped(row: models.Order, old_row: models.Order, logic_row):
    """Order event: on Ship (entering Shipped), sets date_shipped to today."""
    row.date_shipped = datetime.date.today()


def _item_discount_percent(row: models.Item, old_row: models.Item, logic_row):
    """Derive discount_percent: the SysConfig green discount for a green Item of an Order whose discount was approved, else 0."""
    approved = row.order.discount_approved if row.order is not None else False
    green = row.is_green
    if green and approved:
        return models.SysConfig.current(logic_row.session).green_discount_percent
    return Decimal(0)


def declare_logic():
    """Business logic rules for Order Fulfillment."""
    # 1, 2, 3, 4, 5, 6: the moves are rows of fulfillment_transition (initial Started; submit routed by "green")
    Rule.state(column=models.Order.fulfillment_status, action="fulfillment_action", transitions=models.FulfillmentTransition,
               conditions={"green": lambda row, logic_row: row.green_quantity > models.SysConfig.current(logic_row.session).discount_review_quantity})

    # 2: green units, at least one Item, record when submitted
    Rule.copy(derive=models.Item.is_green, from_parent=models.Product.is_green)
    Rule.sum(derive=models.Order.green_quantity, as_sum_of=models.Item.quantity, where=lambda row: row.is_green == True)
    Rule.count(derive=models.Order.item_count, as_count_of=models.Item)
    Rule.constraint(validate=models.Order, when_condition=lambda row: row.fulfillment_action == 'submit', as_condition=lambda row: row.item_count > 0, error_msg="Order {row.id} must have at least one Item to be submitted", name="submit_needs_items")
    Rule.early_row_event(on_class=models.Order, calling=_record_submit, when_condition=lambda row: row.fulfillment_action == 'submit', name="record_submit")

    # 3, 4: only a manager approves or rejects; approve records who and when, and green Items get the discount
    Rule.constraint(validate=models.Order, when_condition=lambda row: row.fulfillment_action in ('approve_discount', 'reject_discount'), as_condition=lambda row: _current_user_is_manager(), error_msg="Only a manager may approve or reject a discount", name="discount_decision_by_manager")
    Rule.early_row_event(on_class=models.Order, calling=_approve_discount, when_condition=lambda row: row.fulfillment_action == 'approve_discount', name="approve_discount")
    Rule.formula(derive=models.Item.discount_percent, calling=_item_discount_percent)

    # 5: Ship must be Paid first, and sets date_shipped
    Rule.constraint(validate=models.Order, when_condition=lambda row: row.fulfillment_status == 'Shipped', as_condition=lambda row: row.payment_status == 'Paid', error_msg="Order {row.id} must be Paid before it is Shipped (it is {row.payment_status})", name="ship_needs_payment")
    Rule.early_row_event(on_class=models.Order, calling=_set_date_shipped, when_condition=lambda row: row.fulfillment_status == 'Shipped', name="set_date_shipped")

    # 7: the lock - user-edited columns change only while Started (actions change other columns, or run as an action)
    Rule.constraint(validate=models.Order, as_condition=lambda row, logic_row: logic_row.is_inserted() or logic_row.old_row.fulfillment_status == 'Started' or row.fulfillment_action is not None or not logic_row.are_attributes_changed([models.Order.notes, models.Order.customer_id, models.Order.item_count, models.Order.date_shipped, models.Order.discount_approved, models.Order.approved_by, models.Order.approved_on, models.Order.submitted_on]), error_msg="Order {row.id} is {row.fulfillment_status}: it can be changed only by its actions", name="order_locked")
    Rule.constraint(validate=models.Item, as_condition=lambda row, logic_row: logic_row.is_inserted() or row.order.fulfillment_status == 'Started' or not logic_row.are_attributes_changed([models.Item.quantity, models.Item.product_id]), error_msg="Item {row.id}: its Order is no longer Started, and can be changed only by its actions", name="item_locked")
```

Notes:

- **The numbers in the comments** (`# 2:`, `# 3, 4:`) are the requirement numbers: each rule traces to its sentence.
- **The docstrings state intent**, in the form `<Object> event: what it does and why` or `Derive <column>: ...`. The
  Requirements Traceability Report and the logic diagrams quote them, so a reviewer reads *what* a function does
  without opening the code.
- **`when_condition`** makes a constraint or event apply only on the change that makes it True: the checks on Submit
  and on the discount decision read the action (`row.fulfillment_action == 'submit'`), and the checks on Ship read
  the new state. None of them re-checks Orders that were already in that state.
- **The discount is an input, not a patch.** Approve Discount sets `discount_approved`; the formula
  `Item.discount_percent` derives the percent, and the existing amount formula, sums, balance and credit check
  re-derive from it.
- **Payment** is the same shape, in a few lines (`order_payment.py`):

```python title="logic/logic_discovery/order_to_cash/order_payment.py"
def declare_logic():
    """Business logic rules for Order Payment."""
    # 1, 2, 3: the moves are rows of payment_transition (initial Unpaid)
    Rule.state(column=models.Order.payment_status, action="payment_action", transitions=models.PaymentTransition)
    # 2: Invoice needs a Submitted Order
    Rule.constraint(validate=models.Order, when_condition=lambda row: row.payment_status == 'Invoiced', as_condition=lambda row: row.fulfillment_status == 'Submitted', error_msg="Order {row.id} must be Submitted before it is Invoiced (it is {row.fulfillment_status})", name="invoice_needs_submitted")
```

&nbsp;

## The state diagrams

The Requirements Traceability Report draws a diagram for each state, from the rule and its transition rows:

```mermaid
stateDiagram-v2
    state "Started" as s0
    state "Discount Review" as s1
    state "Submitted" as s2
    state "Shipped" as s3
    state "Cancelled" as s4
    [*] --> s0
    s0 --> s1 : submit [green]
    s0 --> s2 : submit
    s1 --> s2 : approve_discount
    s1 --> s2 : reject_discount
    s2 --> s3 : ship
    s0 --> s4 : cancel
    s1 --> s4 : cancel
    s2 --> s4 : cancel
    s3 --> [*]
    s4 --> [*]
```

```mermaid
stateDiagram-v2
    state "Unpaid" as s0
    state "Invoiced" as s1
    state "Paid" as s2
    [*] --> s0
    s0 --> s1 : invoice [fulfillment_status Submitted]
    s1 --> s2 : pay
    s2 --> [*]
```

`[fulfillment_status Submitted]` is a check across the two states: Invoice is offered only once the Order is Submitted.

&nbsp;

## The action buttons

Each action is a button on the Order page. Only the actions allowed in the Order's current state are shown: here, an
Order in Discount Review offers Approve Discount, Reject Discount and Cancel.

![Order in Discount Review, with its action buttons](images/transitions/order-actions.jpg)

A program or an AI agent can take the same actions, with the same checks, in either of two ways:

- **Call the action:** `POST /api/Order/6/approve_discount`. This is what the button does. Each action is named in
  Swagger, and to MCP.
- **Set the action attribute:** `PATCH /api/Order/6` with `{"fulfillment_action": "approve_discount"}`. This is an
  ordinary update, so it can carry other changes in the same transaction.

Either way, `Rule.state` changes the state, and a rejected action returns a 400 with the reason, such as "action ship is
not allowed in fulfillment_status Started". Both are defined in `database/customize_models.py`.

The buttons are declared in `ui/admin/admin.yaml`:

```yaml title="ui/admin/admin.yaml"
Order:
  actions:
  - name: approve_discount
    label: Approve Discount
    show_when: 'record["fulfillment_status"] == "Discount Review"'
```

&nbsp;

## Creation

In the Manager, paste this into your AI assistant:

```text title="Create the project"
Create basic_demo_states from samples/prompts/basic_demo_states.prompt
```

It starts from the basic demo database, adds the tables and columns the states need, adds security (the manager role
approves discounts), and writes the rules.

&nbsp;

## What to look at

- **The schema:** the state and transition tables the build added (`fulfillment_state`, `fulfillment_transition`,
  `payment_state`, `payment_transition`), and the new columns (green Products, the discount, who approved it).
- **The rules:** `logic/logic_discovery/order_to_cash/`. The prompt names a process (Order to Cash), so its use cases
  are grouped beneath it.
- **The report:** the [Requirements Traceability Report](Behave-Logic_Report-bd-transitions.md) for this sample: each
  requirement, its rules, its logic diagram and its state diagram.
- **The judgment calls:** `docs/requirements/` holds `ad-libs.md`: every decision the AI made beyond the prompt,
  including how it implemented the actions.

&nbsp;

## Appendix - Work In Progress

This sample is new, and the work behind it is under review. This appendix summarizes what was built, the design
decisions open for discussion, and the known gaps. Status (Dec 10 2026): working end to end on this sample; not yet
through a full release build or a blind rebuild from the prompt.

&nbsp;

### What it is

Many documents are edited for a while, then an **action** makes them count: submit, approve, ship.
This work makes that a first-class pattern:

- **LogicBank `Rule.state`** (1.35.0): one rule per state column. The transitions are rows of a
  table (from, action, to, condition), so they are data, not code.
- **Action buttons** in the Admin App (SRA 0.2.0), each calling an API operation on the row.
- **Context engineering** that teaches the AI to recognize states in a prompt and build them this way.
- **A reference sample**, `samples/data_modeling/basic_demo_states`, with a Docs page.

&nbsp;

### What changed, and what to look at

**LogicBank** (released as 1.34.12, 1.34.13, 1.35.0)

| Change | Look at | Why it matters |
|---|---|---|
| `Rule.state` | `logic_bank/extensions/state.py`; tests `examples/state_transitions` (9) | The new rule type. Most of the review effort belongs here |
| Condition lambdas may take `(row, logic_row)` | `rule_type/abstractrule.py`, `constraint.py`, `row_event.py`; `examples/condition_logic_row` | One-line locks and from-to checks instead of `calling=` functions |
| Quoted `server_default` fix (issue #41) | `exec_row_logic/logic_row.py` (`unquote_sql_literal`); `examples/server_default_quoted` | Text defaults arrived as `'Started'`, quotes included |

How `Rule.state` works, in brief:

- **The action is a transient attribute** (`fulfillment_action`), installed by the rule. Its setter calls
  `flag_modified` on the state column, so an action alone is an UPDATE and the rules run.
- **Routing:** several rows for one (from, action) are tried conditioned-first. A condition is a name; the rule's
  `conditions=` maps it to a lambda. A condition chooses a route; it never changes the state by itself.
- **Enforced on every path:** a new row starts in the initial state; an action needs a transition; setting the state
  directly needs a transition with no action.
- **Cleanup:** the action is cleared after flush, and on rollback (a rejected action must not repeat on the next commit).
- **Re-routing:** while an action is pending, the rule routes again each time the row's logic runs in that flush,
  so Items added in the same transaction as Submit are counted.

**GenAI-Logic (ApiLogicServer-src)**

| Change | Look at |
|---|---|
| CE: states section rewritten around `Rule.state` | `prototypes/base/docs/training/logic_bank_api.md` 1.0.37, "Work in Progress, then Actions" |
| Traceability report draws a state diagram per state column | `prototypes/base/test/api_logic_server_behave/requirements_traceability_report.py` 2.25 |
| `admin.yaml` is replaced on rebuild when the user has not edited it (content hash, not timestamps) | `create_from_model/ui_admin_creator.py` |
| Modernization: action procedures map to `Rule.state` | `prototypes/manager/system/modernization/extraction.md` 1.7 |
| LogicBank pin `>=1.35.00` | `requirements.txt`, `pyproject.toml`, `requirements-no-cli.txt` |
| Sample, prompt | `samples/data_modeling/basic_demo_states`, `samples/prompts/basic_demo_states.prompt` |
| Smaller: process level in the logic-folder stubs; `basic_demo_eai` logic uses rule names and the two-argument lambda | `use_case.py`, `readme_logic_discovery.md`; `samples/basic_demo_eai/logic` and `eai_subscribe.md` 1.10 |
| SRA build, test and ship procedure | `dev-architecture.md` 2.50, `sra-test-plan.md`, `internal_dev/code_base/sra-assessment-2026-12-09.md` |

**SRA (safrs-react-admin) 0.2.0**

- `src/components/DynInstance.tsx`: action buttons on the record page, from `admin.yaml` `actions:`
  (name, label, quoted `show_when`). About 60 lines.
- `src/rav4-jsonapi-client/authClient.ts`: Keycloak errors now keep the server's message.
- The build is in gold's `safrs-react-admin-npm-build/` (gitignored); the nw tour passed on it (`sra-test-plan.md`).

**Docs:** `Sample-Basic-States.md` (new), its screenshots in `images/transitions/`, the `Manager-readme.md` mapping and the nav entry.

&nbsp;

### Design decisions to push back on

1. **A proposed state is validated; an action is the richer way to propose one.** Setting the state needs a transition
   row with no action; an action lets the rules choose the next state. When both are possible for the same
   change, should the sample offer one, or is it right to let the data decide?
2. **Transitions are data, conditions are code.** The business can add or remove routes, but not change what
   `green` means. Right split?
3. **The lock ("no edits once Submitted") is not part of `Rule.state`.** It is a one-line constraint. Should the rule
   take a `locked_in=` list instead?
4. **One action attribute per state column** (`fulfillment_action`, `payment_action`), not one shared `action`.
   Avoids name collisions; costs one more name per state.
5. **Entry events can fire for a route that is later re-routed** in the same flush. Side effects (messages) belong in
   after-flush events, which see the final state. Acceptable, or should the rule defer entry events?
6. **Buttons are `@jsonapi_rpc` methods** added to the model in `customize_models.py`. Simple, discoverable in
   Swagger and MCP; but each action is code the build must write.
7. **SRA's `show_when` uses `eval`** on strings from `admin.yaml`. Fine for developer-owned files; fragile (YAML quoting).

&nbsp;

### Known gaps

- **Not yet verified:** a blind rebuild from the prompt with the new CE (after the next BLT); opt-locking on a bare
  `POST .../submit`; the report's id-to-name lookup on a project with numeric state ids.
- **Fixed Dec 10**, in the build at the Manager root (`basic_demo_states`), not yet in the reference sample:
  the state columns are foreign keys to their state tables; an action can also be sent by PATCH (the action
  attribute is exposed to the API); a rejected action is a 400 with the reason (LogicBank 1.35.01; it was 500);
  the balance excludes Cancelled Orders; 34 Behave scenarios pass; the test data is removed.
- **SRA, older issues:** the stale-config trap, "Invalid Date" on empty dates, the parent total not refreshing after
  adding a child.
