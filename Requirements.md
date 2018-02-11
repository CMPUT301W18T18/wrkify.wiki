# wrkify requirements
### 01 create a task.
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task requester | user chooses to enter a trask | user knows title and description | new task is shown in users tasks |

- user enters title and description
- user creates task
- task has requested status

### 02 view tasks.
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task requester | none | the user exists | none |

- user sees a list of the tasks they requested.
- each task shows that status and title

### 03 edit task.
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task requester | user selects edit task | task has not yet been assigned | task is changed in task list |

- user sees list of fields with their previous values
- user can change the fields
- user returns to the list of tasks with the updated task

### 04 delete task.
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task requester | user chooses delete task | task has not been assigned | task is gone from list |

- user selects the delete button
- user is prompted for confirmation
- task is gone from users task list (if deletion confirmed)

### 05 view task.
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| any | user selelects task | none | none |

- user sees task title, description, status, and lowest bid
- user can return to previous screen

### 06 task status
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| none | none | status is valid | status is valid |

- the task is one of requested, bidded, assigned, or done.

### 07 create profile
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| any | app is first opened | username is not taken | user can log in |

- user enters username and contact information
- user is taken to main screen of app

