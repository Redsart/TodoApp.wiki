# Console App Requirements

Console application, that is used to create and manage Todos.

## Summary

- [Functional requirements](#functional-requirements)
  - [ ] When the user opens the app, he should see a Welcome message and list of available commands.
  - [ ] Each time the screen is changed, the old one should be cleared
  - [ ] The user should be able to create a new Todo.
  - [ ] The user should be able to see list of created Todos.
  - [ ] The user should be able to filter the Todo list.
  - [ ] The user should be able to order the Todo list by specific field.
  - [ ] The user should be able to see details of specific Todo.
  - [ ] The user should be able to change the status of specific Todo.
  - [ ] The user should be able to edit specific Todo.
  - [ ] The user should be able to delete specific Todo.

- [Non Functional requirements](#non-functional-requirements)
  - [x] The application should use XML file to store the data. [~#24~](../issues/24)
  - [ ] The path to the XML should be provided as an argument on app startup.
  - [ ] The app should accept an argument to create an XML file if it does not exists.
  - [x] Use best practices and code standards when developing the app. [~#19~](../issues/19)
  - [ ] The application should have automated tests - [#15](../issues/15), [#16](../issues/16), [~#27~](../issues/27), [~#29~](../issues/29), [#31](../issues/31)
  - [ ] Each unit of code should be made independent and reusable - [#20](../issues/20), [~#27~](../issues/27)
  - [ ] The application should be easy to extend and modify a specific part of it - [#20](../issues/20), [~#27~](../issues/27)

## Functional requirements

- **When the user opens the app, he should see a Welcome message and list of available commands.**
  - The commands should provide a way for the user to access all other features.
  - The screen should look like this:
```
-- TodoApp --
Welcome to your personal task manager. You can use it to create Todo's and track their progress.

Available commands:
    l - See List of created Todo's
    n - Create New Todo
    a - About
    e - Exit
Command: 
```

- **Each time the screen is changed, the old one should be cleared**

- **The user should be able to create a new Todo.**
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

- **The user should be able to see list of created Todos.**
  - The functionality should be accessible by the user by choosing the respective command from the home screen.
  - The user should see a limited number of Todos at the same time.
  - In case there are a lot of Todos and not all of them are visible on the screen, the user should be able to go to previous/next page with Todos.
  - The Todo list should be formatted as a table, with 3 columns: Id, Name, Status.
  - The user should be able to:
    - Select Todo Id to see its full details,
    - Filter the Todo list,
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
    f - Filter Todo list,
    o - Order Todo list,
    p - Show Previous 5 Todo's,
    n - Show Next 5 Todo's,
    b - Go to Back previous screen.
Command:
```

- **The user should be able to filter the Todo list.**
  - The user should be able to search Todo's by: Title, Description, Status, Date due, Created on.
  - The user should see the current list of Todo's.
  - After the list, the user should be prompted for each of the fields. If any is left empty, no filter will be applied on it.
  - After the user enters filter information, he should go back to the List view, with filters applied.
  - The list should like this:
```
-- Filter Todos --
Total: 20. Showing 6-10.

| Id | Title        | Status      |
| -- | ------------ | ----------- |
|  6 | Do something | Open        |
|  7 | Drink beer   | In progress |
|  8 | Sleep        | Done        |
|  9 | Todo A       | Done        |
| 10 | Todo B       | Done        |

Filter by:
  Title: <User input>
  Description: <User input>
  Status (o/i/d): <User input>
  Date due: <User input>
  Created on: <User input>
```
- **The user should be able to order the Todo list by specific field.**
  - The user should be able to order Todo's by: Id, Title, Description, Status, Date due, Created on.
  - The user should see the current list of Todo's.
  - After the list, the user should be prompted select the field to order by it.
  - After the user enters filter information, he should go back to the List view, with order applied.
  - The list should like this:
```
-- Order Todos --
Total: 20. Showing 6-10.

| Id | Title        | Status      |
| -- | ------------ | ----------- |
|  6 | Do something | Open        |
|  7 | Drink beer   | In progress |
|  8 | Sleep        | Done        |
|  9 | Todo A       | Done        |
| 10 | Todo B       | Done        |

Available fields:
  i - Id,
  t - Title,
  n - Description,
  s - Status,
  d - Date Due,
  c - Created on.
Order by:
```

- **The user should be able to see details of specific Todo.**
  - The functionality should be accessible by the user by selecting the Todo from the list of Todo's.
  - The user should see the full Todo details, in order: Id, Title, Description, Status, Date Due, Create on.
  - The user should be able to:
    - Update Todo details,
    - Delete the Todo (after confirmation),
    - Go to previous screen.
  - The page should like this:
```
-- Todo Details --

Id:          6
Title:       Drink beer
Description: You must drink a lot of beer tonight
Status:      Open
Date due:    31.10.2019
Created on:  30.10.2019

Available commands:
    s - Change Status,
    u - Update Todo details,
    d - Delete Todo,
    b - Go to Back previous screen.
Command:
```

- **The user should be able to change the status of specific Todo.**
  - The functionality should be accessible by the user by selecting the Status command from Details screen.
  - The user should be able to set the status to: Open, In progress, Done.
  - If the user does not enter any value, the status will not be changed.
  - After that the user should go to the Details screen.
  - The page should like this:
```
-- Change Todo Status --

Id:          6
Title:       Drink beer
Description: You must drink a lot of beer tonight
Status:      Open
Date due:    31.10.2019
Created on:  30.10.2019

Select status:
    o - Open
    i - In Progress
    d - Done
Status:
```

- **The user should be able to edit specific Todo.**
  - The functionality should be accessible by the user by selecting the Update command from Details screen.
  - The user should be able to edit specific fields - Title, Description, Date due. The other fields cannot be modified.
  - If any field is left empty, it will stay unmodified.
  - When the user is done updating the Todo, he should be prompted to confirm the modification.
  - After that, the user should return to Details screen.
  - The page should like this:
```
-- Update Todo #6 --
Leave empty to keep existing value.

Title: <User input>
Description: <User input>
Date due: <User input>

Confirm changes (y/n): <User input>
```

- **The user should be able to delete specific Todo.**
  - When the user selects the Delete command from the Details screen, he should be prompted to confirm the operation.
  - If the user confirms, the Todo should be deleted, and the he should go to the home screen.
  - If the user cancels the operation, he should go to Details screen.
    - The page should like this:
```
-- Delete Todo --

Id:          6
Title:       Drink beer
Description: You must drink a lot of beer tonight
Status:      Open
Date due:    31.10.2019
Created on:  30.10.2019

Confirm deletion (y/n):
```


## Non Functional requirements

- **The application should use XML file to store the data.**

- **The path to the XML should be provided as an argument on app startup.**
  - If there is no path provided, use default path.
  - In case the file does not exist or it is not a valid XML file, show an error.

- **The app should accept an argument to create an XML file if it does not exists.**
  - If the argument is `true` create XML file, if it does not exist. Do not show error message.
  - If the argument is `false` and the file does not exist - show error message.
  - The default value for the argument is:
    - `false` when path is provided as argument;
    - `true` when default path is used.

- **Use best practices and code standards when developing the app.**
  - Add a static code analyzer to the project.
  - Code duplication should be minimal.

- **The application should have automated tests.**
  - Each unit of code should have unit tests.

- **Each unit of code should be made independent and reusable.**
  - A specific unit should have single responsibility.
  - There should be circular dependencies.

- **The application should be easy to extend and modify a specific part of it.**
  - It should be made possible to create a different kind of app (e.g. desktop, mobile, web) and only change the bits responsible for the UI.
  - The business logic  should be independent from the UI and the data store.
  - A change in the data store method (e.g. JSON, SQL, noSQL) should not require changes in the business logic and the UI.