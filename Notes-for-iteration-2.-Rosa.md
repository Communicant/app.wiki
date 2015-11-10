### Routing the pages
Is ok link them with `<a>` in the navigation bar????


### Events.
link to each event `<a>`
Notes from iteration 2
events has to show:
who create the event (created by:), parent1, parent2, mediator.
no sense to show the mediator
children name
pending should be a line of text saying that the event was confirmed and by who and time and date

### Expenses.
The link should be expenses and no costs. (confusing)
A payment should be associated with a cost (name?) 
Pagination to keep all


#### link every expenses to details, and see just buttons to destroy or edit.
for mobile and tablet make the buttons accesible.
past due in red for costs amounts.

#### payments and costs relations in the same block display like that:
cost : due date : amount (red if is due date past)
    payments applied to this costs: who paid : when : amount (always in green)
    button to add a new payment
               total remain from the cost (cost-payments)

# TODO list (backlog):
1.fix expenses (open a new issue and estimate)
2.fix events (open a new issues and estimate)

If we have new user stories (new issue and estimate)

Change iterations if we need it.

Level of importance: (be realistic with time in the estimations, count the numbers S:3, M:5, L:8, XL:13)
1. Punchlist (what was left in details from last iteration)
2. Old user stories from last iteration (big things we haven't done)
3. If we have new user stories
 

## Notes after iteration from the group

#### Expenses 
changing color in numbers (negative numbers are red and positive are green)jQuery??????
reorganizing the table from Ruby side:
   Costs are the main point and everything  goes around them (due date, description, amount, child's name)
   Payments view will be on click on the cost and should show: date of payment, paid by, amount.
For FE, jQuery selector on the symbol like a triangle or even clicking on the cost and showing the payments associated to this cost and an add a new payment

#### Events
linking every event to their details.
