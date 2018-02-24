# wrkify requirements
### 01 create a task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | user chooses to create a task | user knows title and description | new task created and shown in requested tasks | US 1.01.01, US 01.01.02, US 01.01.03, US 02.02.01  |

#### flow
1. requester enters title and description, possibly selects location and/or image
2. requester confirms creation
3. new task created with "requested" status, and is shown to requester

#### exception flow
1. user enters an invalidly formated peice of information.

1.1. user is told to enter that peice of information again.

### 02 view own requested tasks.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | task requester navigates to list view | the requester exists as a user | the requester sees information about their requested tasks | US 1.02.01 |

#### flow
1. requester navigates to view
2. requester sees a list of the tasks they requested, and each item shows status and title

#### exception flow

### 03 edit task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | user selects task to edit from list | task exists | task is changed | US 1.03.01, US 01.01.02, US 01.01.03  |

#### flow
1. requester selects a task to edit
2. requester sees fields with their current values (title < 30 chars, dectription < 300 chars)
3. requester can change the fields, then confirm or cancel
4. requester returns to the list of tasks with the updated task, or original if cancelled

#### exception flow
1. user enters an invalidly formated peice of information.

1.1. user is told to enter that peice of information again.

### 04 delete task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task requester | user selects task to delete | task has not been assigned | task is gone from list | US 1.04.01 |

#### flow
1. user selects task
2. user chooses to delete the task
3. user is prompted for confirmation
4. task is gone from users task list (if deletion confirmed)

#### exception flow
1. user enters an invalidly formated peice of information.

1.1. user is told to enter that peice of information again.

### 05 view task.
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| any | user selects task | task exists | user gets details about selected task | 2.01.01 |

#### flow
1. user goes to desired task list 
2. user selects task
3. user sees task title, description, status, and lowest bid

#### exception flow

### 06 create profile
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| any | user chooses to make account | username is not taken, username is 24 characters or less | user can log in | US 3.01.01, US 03.01.02, US 03.01.03 |

#### flow
1. user goes to login screen, chooses to register account
2. user enters username, phone number and password
3. user is taken to main screen of app, logged in

#### exception flow
1. user enters an invalidly formated peice of information.

1.1. user is told to enter that peice of information again.

### 07 edit profile
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| any | user selects edit profile | profile changed | US 3.02.01, US 03.01.03 |

#### flow
1. user goes to profile and selects edit
2. user changes information, selects confirm or cancel
3. profile now shows new info (if confirmed)

#### exception flow
1. user enters an invalidly formated peice of information.

1.1. user is told to enter that peice of information again.

### 08 view profile
| actor | trigger | precondition | postcondition | related artifact|
|-------|---------|--------------|---------------|-----------------|
| any | user selects a username | username is valid | user sees other user's information | 3.03.01 |

#### flow
1. user selects username
2. user sees the other user's profile

#### exception flow

### 09 search
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task provider | task provider selects search | task provider knows search terms | the search results are displayed | 4.01.01 and 4.02.01 |

1. user selects search
2. user enters search terms
3. sorted matches with status of requested or bidded are shown, with information
4. user can select a task to get more info

#### exception flow

### 10 bid
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task provider | task provider selects task | task provider knows how much to bid | task has new bid | 5.01.01, US 02.02.01 |

#### flow
1. task provider selects task
2. task provider enters a price
3. task provider is prompted for confirmation
4. bid is set for task

#### exception flow
### 11 show bidded tasks provider
| actor | trigger | precondition | postcondition | related article |
|-------|---------|--------------|---------------|-----------------|
| task provider | user selects show bidded tasks | user has an account | user sees a list of their bids | 5.02.01 |

#### flow
1. task provider chooses to view all their bidded tasks
2. task provider is shown list of all tasks they have bidded on with title, name lowest bid, lowest bid,and their bid.

#### exception flow

### 12 task bid notification
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | a bid is placed | task is owned by user | user is notified | US 05.03.01 |

#### flow
1. notification showing new bid is pushed to requester, showing new bid price.

#### exception flow

### 13 show bidded tasks requester
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects view bidded tasks | none | user sees tasks having bids | US 05.04.01 |

#### flow
1. requester chooses to view their tasks having bids
2. task requester is shown a list of their tasks that have status: bidded.

#### exeption flow

### 14 accept/view bids on task
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | selects a task| task has bids | status of task becomes assigned | US 5.05.01, US 05.06.01, US 02.02.01 |

#### flow
1. task requester chooses a task and is shown its bids
2. requester can select a bid
3. requester can accept or decline bid
4. task requester is prompted for confirmation
5. bid is removed, or assigned

#### exception flow

### 15 decline bid
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | task requester selects a task | task has bid | bid is removed | US 05.07.01, US 02.02.01 |

#### flow
1. task requester chooses a task
2. task requester chooses a bid
3. task requester is prompted for confirmation
4. bid is declined

#### exception flow

### 16 view assigned tasks provider
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------|------------------|
| task provider | provider selects view assigned tasks | none | user sees assigned tasks | US 06.01.01 |

#### flow
1. user is shown all tasks they have been assigned, with their information

#### exception flow

### 17 view assigned tasks requester
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects view assigned tasks | none | none | US 06.02.01 |

1. requester is shown all of their tasks with status assigned and the task providers
they have been assigned to

### 18 complete task
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects to finish | task is assigned | status=done | US 07.01.01, US 02.02.01 |

#### flow
1. requester finds task
2. requester sets it to done
3. requester is prompted for confirmation
4. task status becomes done

#### exception flow

### 19 unassign task
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects task | task is assigned | status=requested | US 07.02.01, US 02.02.01 |

#### flow
1. user finds task
2. user sets task to requested
3. user is prompted for confirmation
4. task status becomes requested

#### exception flow

### 20 offline behavior
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | internet is disconnected | none | task changes uploaded when connected | US 08.01.01 |

#### flow
1. network disconnects
2. task requester adds or edits task normally
3. network reconnects
4. task is uploaded

#### exception flow
1. task fails to upload

1.1 task is stored and uploaded when network connects

### 21 attach photograph
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user creates task or chooses attach | photo is less than 65536 bytes | photo is on task | US 09.01.01 US, 09.03.01|

#### flow
1. user selects attach photo from some task editing context
2. user chooses a photo from their photo album
3. photo is visible on the task

#### exception flow
1. photo is too large

1.1 photo is downsampled or rejected

### 22 view photograph
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| any | user views a task | task has photo | none | US 09.02.01 |

#### flow
1. user sees thumbnails in task details
2. user selects thumbnail to see full picture

#### exception flow


### 23 set location
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | user selects set location | task exists or is being created | task has an attached location | US 10.01.01 |

#### flow
1. user is given a map centered on the users current location.
2. user can move the map to select a location
3. user sets location
4. user returns to the task, with the location shown

#### exception flow
1. location is not available on device

1.1 map is zoomed out on world for user to select

### 24 view task location
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| any | user views a task | task has a location | none | US 10.02.01 |

#### flow
1. user sees the location of a task on the task page
2. user can view the exact location on a map through some interaction

#### exception flow

### 25 task map
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task provider | user opens task map | there are tasks with locations | none | US 10.03.01 |

#### flow
1. user is shown a map with all available tasks (requested and bidded)

#### exception flow

### 26 checklists requester
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task requester | task creation/edit | none | task has checklist | none |

#### flow
1. task requester enters a list of steps to do the task
2. check list appears on task, with no items checked

#### exception flow

### 27 checklists provider
| actor | trigger | precondition | postcondition | related artifact |
|-------|---------|--------------|---------------| ---------------- |
| task provider | none | task has a checklist and is assigned to user | checklist stauts changed | none |

#### flow
1. task provider checks off part of the task
2. new checklist is visible to all users

#### exception flow