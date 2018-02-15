# wrkify requirements
### 01 create a task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | user chooses to create a task | user knows title and description | new task created and shown in user's requested tasks | US 1.01.01 |

1. user enters title and description, possibly selects location and/or image or takes a picture
2. user confirms creation
3. new task created with "requested" status, and is shown to user

### 02 view own requested tasks.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | task requester navigates to list view | the user exists | the user sees information about their requested tasks | US 1.02.01 |
1. user navigates to view
2. user sees a list of the tasks they requested, and each item shows status and title

### 03 edit task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|-------------------|
| task requester | user selects task to edit from list | task exists | task is changed | US 1.03.01 |

1. user selects a task to edit
2. user sees fields with their current values
3. user can change the fields, then confirm or cancel
4. user returns to the list of tasks with the updated task, or original if cancelled

### 04 delete task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|-------------------|
| task requester | user selects task to delete | task has not been assigned | task is gone from list | US 1.04.01 |

1. user selects task
2. user chooses to delete the task
3. user is prompted for confirmation
4. task is gone from users task list (if deletion confirmed)

### 05 view task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| US 2.01.01 |
| any | user selects task | task exists | user gets details about selected task |

1. user goes to desired task list 
2. user selects task
3. user sees task title, description, status, and lowest bid

### 06 create profile
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------|
| any | user chooses to make account | username is not taken | user can log in | US 3.01.01 |

1. user goes to login screen, chooses to register account
2. user enters username and contact information
3. user is taken to main screen of app, logged in

### 07 edit profile
| actor | trigger | precondition | postcondition | related artifacts |
|-------|---------|--------------|---------------|-------------------|
| any | user selects edit profile | profile changed | US 3.02.01 |

1. user goes to profile and selects edit
2. user changes information, selects confirm or cancel
3. profile now shows new info (if confirmed)

### 08 view profile
| actor | trigger | precondition | postcondition | related artifacts|
|-------|---------|--------------|---------------|
| any | user selects a username | username is valid | user sees other user's information |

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

### 11 show bidded tasks provider
| actor | trigger | precondition | postcondition |
|-------|---------|--------------|---------------|
| task provider | user selects show bidded tasks | none | none |

- task provider is shown all tasks they have bidded on

### 12 task bid notification
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | a bid is placed | task is owned by user | user is notified | US 05.03.01 |

- notification showing new bid is pushed to user showing new bid price.

### 13 show bidded tasks requester
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects view bidded tasks | none | none | US 05.05.01 |

- task requester is shown a list of their tasks that have status: bidded.

### 14 accept bid
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | task requester accepts bid | task has bids | status becomes accpeted | US 05.06.01 |

- task requester chooses a bid
- task requester is prompted for confirmation
- bid status changes

### 15 decline bid
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | task requester selects decline bid | task has bid | bid is removed | US 05.07.01 |

- task requester chooses a bid
- task requester is prompted for confirmation
- bid status changes

### 16 view assigned tasks provider
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task provider | user selects view assigned tasks | none | none | US 06.01.01 |

- user is shown all tasks they have been assigned

### 17 view assigned tasks requester
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects view assigned tasks | none | none | US 06.02.01 |

- user is shown all of their tasks with status assigned and the task providers
they have been assigned to

### 18 complete task
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task provider | user selects to finish | task is assigned | status=done | US 07.01.01 |

- user is prompted for confirmation
- task status becomes done

### 19 unassign task
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects unassign | task is assigned | status=requested | US 07.02.01 |

- user is prompted for confirmation
- task status becomes requested

### 20 offline behavior
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | internet is disconnected | none | task changes uploaded when connected | US 08.01.01 |

- network disconnects
- task requester adds or edits task normaly
- network reconnects
- task is uploaded

### 21 attach photograph
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user creates task or chooses attach | photo is less than 65536 bytes | photo is on task | US 09.01.01 US, 09.03.01|

- user selects attach photo
- user chooses a photo from their photo album
- photo is visible on the task

### 22 view photograph
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| any | user views a task | task has photo | none | US 09.02.01 |

- user sees thumbnails in task details
- user selects thumbnail to see full picture
- user returns to task

### 23 set location
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects set location | task exists or is being created | task has an attached location | US 10.01.01 |

- user is given a map centred on the users current location.
- user can move the map to select a location
- user sets location
- user returns to the task, with the location shown

### 24 view task location
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| any | user views a task | task has a location | none | US 10.02.01 |

- user sees the location of a task on the task page

### 25 task map
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task provider | user opens task map | there are tasks with locations | none | US 10.03.01 |

- user is shown a map with all available tasks (requested and bidded)

