# Creating an Issue

Each issue must have the following details:

- **Title**: Short and descriptive. Must include the part of the project which is affected and short (preferably unique) message describing the requested work (feature, bug, etc.).
- **Comment/Description**: Describe what needs to be done, why it is required, what are the benefits and acceptance criteria. Add any useful resources.
- **Assignees**:  Initially this should be set to the person who is currently working on the task. Initially this is the developer who is implementing the requirements. See "Work Process" below for further details.
- **Labels**: Set the labels describing the task. The required label categories are: `priority`, `status` and `type`.
  - `priority`: Тхe issue priority. Usually this won't change while working on the task.
    - `blocker`: This is blocking another task. Must be done immediately.
    - `high`, `medium`, `low` - Higher priority must be done before lower.
  - `status`: Вhat is the current issue status. While working on the task this will change from `open` to `done`. See "Work Process" below for further details.
    - `open`: Initial status when creating the task, and no work has yet started.
    - `in-progress`: Work has started, but not yet finished. Or there are comments from the review process.
    - `review`: The developer has finished working on the task. Reviewer is making a code review.
    - `done`: The work is done and the review process has passed successfully.
    - `duplicate`: There is already issue for this. Must add comment with the other issue to link them.
    - `wont-fix`: This issue won't be worked on. Must add comment describing why.
  - `type`: What is the type of work that needs to be done? Usually this won't change while working on the task.
    - `enhancement`: New feature or improving the code.
    - `bug`: Fix a problem in the project.

# Work Process

...