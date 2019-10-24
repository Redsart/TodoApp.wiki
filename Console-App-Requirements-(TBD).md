# Console App Requirements

Console application, that is used to create and manage Todos.

## Functional requirements

- [ ] When the user opens the app, he should see a Welcome message and list of available commands.
The commands should provide a way for the user to access all other features.

- [ ] The user should be able to create a new Todo.
  - The functionality should be accessible by the user by choosing the respective command from the home screen.
  - The user should be prompted to enter the task details, one by one.
  - The Todo should have the following details provided by the user:
    - Title - Short text, max 64 characters. Required, cannot by empty.
    - Description - Long text, max 256 characters. Optional, can be empty.
    - Date due - Date/time in future. The deadline of the Todo. Optional, can be empty.
  - The Todo should have these additional details, populated automatically when it is created:
    - Created on - The date/time when the Todo is created.
    - Status - This is limited to the following values: Open, In Progress, Done.

TBD:
- [ ] The user should be able to see list of created Todos.
- [ ] The user should be able to see details of specific Todo.
- [ ] The user should be able to edit specific Todos.
- [ ] The user should be able to see delete specific Todo.

## Non Functional requirements

TBD