# Task Management Application

## On load 
   -`retrieve data`

## ReceivedData (Model)
- Sort data into:
  - `headerData` for headers.
  - `listData` for list items.
  - `itemcardData` for item cards.
- Call `buildHeader` with `headerData` via Controller.
- Call `buildListItem` with `listData` via Controller.
- Call `buildItemCard` with `itemcardData` via Controller.
- Handle error with the message `"no data"`.

## Landing Page / All Tasks View (View)
- **Header**: Displays "All Tasks".
- **Task List**:
  - Display task items like "Dishwasher" and "Clean my room" with a dropdown button for actions.
  - Task items are clickable and navigate to a detailed task view.

### Plus Button (Controller)
- Located at the bottom of the screen.
- On click, display the form to add a new task list item.

### Navbar (View)
- **Home Button**: Navigates back to the landing page.

## New Task List Page (View)
- **Header**: Displays "New Tasks List".
- **Task List**:
  - Displays individual task items like "Tasks list item".
  
### Plus Button (Controller)
- Located at the bottom of the screen.
- On click, display the form to add a new list item.

## Task Details Page (View)
- **Header**: Displays the name of the selected task, such as "Clean my room" or "Dishwasher".
- **Task Items**:
  - Display individual items associated with the task, such as "cloth", "socks", and "shoes" for "Clean my room".
  - Each item has a dropdown button for further actions.

### Plus Button (Controller)
- Located at the bottom of the screen.
- On click, display the form to add a new item to the task list.

### Home Button (Controller)
- Located in the navbar at the bottom of the screen.
- On click, navigate back to the main landing page.

## Dropdown Menu (View)
- Each task item and list item has an associated dropdown button.
- **Done Button**: Marks the item as completed.
- **Remove Button**: Deletes the item.
- **Edit Button**: Allows editing the item's details.

## Confirmation Modal (View)
- **Are You Sure Modal**: Appears when trying to delete or complete an item.
  - **Yes Button (Controller)**: Confirms the action and updates the View.
  - **No Button (Controller)**: Cancels the action and closes the modal.
