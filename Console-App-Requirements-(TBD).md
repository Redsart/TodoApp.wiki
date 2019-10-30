# Console App Requirements

Console application, that is used to create and manage Todos.

## Functional requirements

- [ ] When the user opens the app, he should see a Welcome message and list of available commands.
The commands should provide a way for the user to access all other features.
The screen should look like this:
```
-- TodoApp --
Welcome to your personal task manager. You can use it to create Todo's and track their progress.

Available commands:
    l - See List of created Todo's
    n - Create New Todo
    s - Search Todo's
    a - About
    e - Exit
Command: 
```

- [ ] Each time the screen is chaned, the old one should be cleared

- [ ] The user should be able to create a new Todo.
  - The functionality should be accessible by the user by choosing the respective command from the home screen.
  - The user should be prompted to enter the task details, one by one.
  - The Todo should have the following details provided by the user:
    - Title - Short text, max 64 characters. Required, cannot by empty.
    - Description - Long text, max 256 characters. Optional, can be empty.
    - Date due - Date/time in future. The deadline of the Todo. Optional, can be empty.
  - The Todo should have these additional details, populated automatically when it is created:
    - Id - Unique identifier for the Todo.
    - Created on - The date/time when the Todo is created.
    - Status - This is limited to the following values: Open, In Progress, Done.
  - When the Todo is created, the user should be able to
    - Create another Todo,
    - See the full details of the new Todo,
    - Go to previous screen or see a screen.
  - The screen for creating a new Todo should look like this:
```
-- New Todo --

Title: <User enters a title>
Description: <User enters a description>
Date Due: <User enters a valid date>

Todo was created! Id: <Print Todo ID>

Available commands:
    n - Create New Todo,
    d - See Todo Details,
    b - Go Back to previous screen.
Command:
```

- [ ] The user should be able to see list of created Todos.
  - The functionality should be accessible by the user by choosing the respective command from the home screen.
  - The user should see a limited number of Todos at the same time.
  - In case there are a lot of Todos and not all of them are visible on the screen, the user should be able to go to previous/next page with Todos.
  - The Todo list should be formatted as a table, with 3 columns: Id, Name, Status.
  - The user should be able to:
    - Select Todo Id to see its full details,
    - See previous todos (if any),
    - See next todos (if any),
    - Go to previous screen.
  - The list should like this:
```
-- List of Todos --
Total: 20. Showing 6-10.

| Id | Title        | Status      |
| -- | ------------ | ----------- |
|  6 | Do something | Open        |
|  7 | Drink beer   | In progress |
|  8 | Sleep        | Done        |
|  9 | Todo A       | Done        |
| 10 | Todo B       | Done        |

Available commands:
    Task Id - See full task details,
    p - Show Previous 5 Todo's,
    n - Show Next 5 Todo's,
    b - Go to Back previous screen.
Command:
```

- [ ] The user should be able to see details of specific Todo.
  - The functionality should be accessible by the user by selecting the Todo from the list of Todo's.
  - The user should see the full Todo details, in order: Id, Title, Description, Status, Date Due, Create on.
  - The user should be able to:
    - Update Todo details,
    - Delete the Todo (after confirmation),
    - Go to previous screen.
  - The page should like this:
```
-- Todo Details --
Total: 20. Showing 6-10.

Id:          6
Title:       Drink beer
Description: You must drink a lot of beer tonight
Status:      Open
Date due:    31.10.2019
Created on:  30.10.2019

Available commands:
    u - Update Todo,
    d - Delete Todo,
    b - Go to Back previous screen.
Command:
```

TBD:
- [ ] The user should be able to edit specific Todos.
- [ ] The user should be able to see delete specific Todo.

## Non Functional requirements

TBD