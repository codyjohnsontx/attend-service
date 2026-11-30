# Service department

The words attend-service uses for a motorcycle dealership's service department: the work orders that carry a bike through the shop, the lines on them and the people who move them. Where Attend already has a word for the same thing (customer, unit), this glossary reuses it; on a conflict, this glossary wins for attend-service.

## Work orders and workflows

**Work order**:
The record of one job on one unit, from the moment the bike is written up until it is closed, or cancelled where its workflow has a Cancelled stage.
_Avoid_: Ticket, job card, repair order

**Workflow**:
The set of stages a work order moves through. The service writer picks one when the bike is written up and may switch to another mid-job.
_Avoid_: Process, template

**Classic workflow**:
The workflow with the stages Estimate, Approved by customer, In progress, Waiting on parts, Ready for pickup and Closed, plus Cancelled from any stage. Waiting on parts can return to In progress.

**Lean workflow**:
The workflow with the stages Open, In progress, Ready and Closed, where waits are wait flags rather than stages.

**Detailed workflow**:
The Classic workflow plus the stages Waiting on warranty approval and Quality check before Ready.

**Stage**:
Where a work order currently sits within its workflow.
_Avoid_: Status, state, step

**Wait flag**:
A marker on a Lean work order that it is waiting on something, used in place of a waiting stage.

**Workflow switch**:
A change of a work order from one workflow to another mid-job. The service writer always picks the stage it lands in, and the change history keeps the switch.

**Cancelled**:
The stage a Classic or Detailed work order can be moved to from any stage when the job will not be done.

**Reopen**:
Moving a closed work order back into work. Only the service manager may reopen.

## Lines and payers

**Line**:
One item of work or material on a work order. Every line is either a labour line or a parts line and has exactly one payer.
_Avoid_: Entry

**Labour line**:
A line for work a technician does.

**Parts line**:
A line for a part fitted or supplied on the work order.

**Payer**:
Who pays for a line: customer pay, warranty or internal.
_Avoid_: Pay type, billing type

**Customer pay**:
A payer meaning the customer pays for the line.

**Warranty**:
A payer meaning the manufacturer pays for the line, which needs warranty approval before it goes ahead.

**Warranty approval**:
The approval a warranty line needs before the manufacturer pays; only the service manager gives it.

**Internal**:
A payer meaning the dealership pays for the line, as for shop units and used bikes being prepped.
_Avoid_: Shop pay, in-house

## Estimates and customer contact

**Estimate**:
The priced lines the service writer puts to the customer before work starts.
_Avoid_: Quote

**Estimate approval**:
The customer's yes to an estimate. A text approval (a YES reply or an Approve tap on the estimate text) is recorded automatically with a timestamp; a phone or in-person approval is recorded by the service writer, who notes how it was given.

**Additional work**:
A new line found once work has started that the customer must approve before it is done.
_Avoid_: Upsell, add-on

**Customer text**:
An SMS sent to the customer automatically when an estimate is ready for approval, the bike is ready for pickup, the job is waiting on parts (with an expected date) or additional work is found.

## The unit and its owner

**Customer**:
The person who owns a unit and pays for customer pay lines; the same customer Attend knows.
_Avoid_: Client

**Unit**:
The motorcycle a work order is for. A unit may have no customer, as for shop units and trade-ins.
_Avoid_: Vehicle

**VIN match**:
The link between a unit here and the same unit in Attend's customer records, made by its VIN so both apps mean the same bike.

**Shop unit**:
A unit the dealership itself owns and works on, with no customer.

## People

**Service writer**:
The person who writes the bike up, opens the work order, builds the estimate, records a phone or in-person estimate approval, marks it ready and closes it. Attend calls the same person the service advisor.
_Avoid_: Writer-up, front desk

**Technician**:
The person who starts work, sets a work order waiting on parts and finishes their own lines.
_Avoid_: Mechanic, tech

**Parts counter**:
The person who marks parts arrived for a work order.
_Avoid_: Parts guy, parts desk

**Service manager**:
The person who may do anything to a work order, and who alone gives warranty approval and reopens a closed work order.

## History

**Change history**:
The record of every change made to a work order: who changed what and when. Its rows are never edited or deleted (see [ADR 0001](./docs/adr/0001-append-only-work-order-history.md)).
_Avoid_: Audit trail

## Open questions

These were not settled with the project owner and are left open here rather than guessed:

- Whether screens and the API say "service writer" or Attend's "service advisor" for the same person.
- Exactly where Waiting on warranty approval sits in the Detailed workflow, and which wait flags the Lean workflow has.
- Whether the Lean workflow allows Cancelled.
- Who may cancel a work order, beyond the service manager's right to do anything.
- What a labour line and a parts line hold (operation, hours, rate, part number, quantity, price, source), and how a part reaches a parts line ([#6](https://github.com/codyjohnsontx/attend-service/issues/6)).
- What warranty approval covers and how Power Automate carries it ([#13](https://github.com/codyjohnsontx/attend-service/issues/13)).
- Who sends the customer text: attend-service through Attend, or Twilio directly ([#5](https://github.com/codyjohnsontx/attend-service/issues/5)).
- What a unit records beyond its VIN (year, make, model, mileage in).
- Who approves additional work on a work order whose unit has no customer, such as a shop unit or trade-in.
- Whether customer texts are skipped or sent to someone else for a work order whose unit has no customer.
