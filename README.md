# task-autosort

A personal task management system that automatically categorises and tags tasks, automatically schedules tasks into your calendar (and reappears when relevant again), and shows different views to help with focus and bulk execution.

The purpose of this design is to make it as easy as possible to execute and complete small tasks that tend to build up and add to the feeling of overwhelm.

## Data architecture

### Categories

- Desk
  - Communication
      - Phone calls
      - Emails
      - Reply to texts
      - Letters & notes
  - Computer admin
      - Payments & bills
      - Scheduling (including booking travel and accommodation)
      - Buying stuff online
      - Forms
    - Deep work & creative
- House
    - Putting things away
    - Cleaning
    - Cooking
    - Laundry
- Outside
    - Printing
    - Shopping
    - Delivery/pick up

- “Someday” lists
    - To watch
    - To read
    - To listen to
    - Personal project ideas

For flexibility, a task may have more than one category, however it is strongly discouraged unless there really is no clear single category (for example, scheduling an appointment over the phone requires both scheduling and making a phone call)

### Tags

All tags are optional.

- Urgency
  - Now
  - Later
- MSCW
  - Must
  - Should
  - Could
  - Won't (task is automatically archived when tagged with "Won't"
- Progress status
  - Pending
  - Scheduled
  - In progress
  - Done
- Life split
  - Personal
  - Work
  - Family

### Subtask handling

Each subtask is a task in itself, and simply refers to its parent task. If a parent task has children subtasks it will also keep a list of linked child tasks. This means every subtask can have the full spectrum of metadata and features available to it just like any other task.
