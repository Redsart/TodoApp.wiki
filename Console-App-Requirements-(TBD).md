# Console App Requirements

Console application, that is used to create and manage Todos.

## Functional requirements

- [ ] When the user opens the app, he should see a Welcome message and list of available commands.
The commands should provide a way for the user to access all other features.
The screen should look like this:
```
--- TodoApp ---
Welcome to your personal task manager. You can use it to create Todo's and track their progress.
Available commands:
    1: See all Todo's
    2: Create New Todo
    3: Search Todo's
    9: About
    0: Exit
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
  - When the Todo is crated, the user should see a screen with the details of the new Todo.

- [ ] The user should be able to see list of created Todos.
  - The functionality should be accessible by the user by choosing the respective command from the home screen.
  - The user should see a limited number of Todos at the same time.
  - In case there are alot of Todos and not all of them are visible on the screen, the user should be able to go to previous/next page with Todos.
  - The Todo list should be formatted as a table, with 3 columnt: Id, Name, Status.
  - The user should be able to select a Todo from the list in order to see full Todo details.
  - The list should like this:
```
Total Todos: 20. Showing 6-10.
| Id | Name         | Status      |
| -- | ------------ | ----------- |
|  6 | Do something | Open        |
|  7 | Drink beer   | In progress |
|  8 | Sleep        | Done        |
|  9 | Todo A       | Done        |
| 10 | Todo B       | Done        |

Available commands:
    Task Id - See full task details,
    p - Show previous 5 Todo's,
    n - Show next 5 Todo's,
    b - Go to previous screen.
Command:
```
    - The 'p' Command should not be available if showing the first Todo's and there are no previous Todos.
    - The 'n' Command should not be available if showing the lastTodo's and there are no next Todos.

TBD:
- [ ] The user should be able to see details of specific Todo.
- [ ] The user should be able to edit specific Todos.
- [ ] The user should be able to see delete specific Todo.

## Non Functional requirements

TBD