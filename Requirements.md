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

### 06 create profile
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| any | app is first opened | username is not taken | user can log in |

- user enters username and contact information
- user is taken to main screen of app

### 07 edit profile
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| any | user selects edit profile | user has a profile |  |

- user edits profile
- profile now shows new info

### 08 view profile
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| any | user selects a username | username is valid | none

- users sees the username along with the corresponding contact information

### 09 search
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task provider | task provider selects search | task provider knows search terms | the search results are displayed |

- user enters search terms
- a sorted list of tasks is displayed all with status requested or bidded
- each task shows title and a status with the option to display more info

### 10 bid
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task provider | task provider selects bid | bid is smaller than current bid | bid is the new bid on task |

- task provider enters a price
- task provider is prompted for confirmation
- bid is set for task

### 11 show bidded tasks
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task provider | tbd | none | none |

- task provider is show all tasks they have bidded on