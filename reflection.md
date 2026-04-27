## How did you ensure unique keys for your list items?

I used a unique id for each task and passed it as the key when rendering the list with .map() I generated the IDs using crypto.randomUUID() to ensure they were unique and avoided rendering isssues in React.

## What considerations did you make when implementing the filtering functionality?

I made sure the filtering logic handled cases where no filter was selected by returning all tasks. I also separated the filter state from the task data and used coditional checks to match tasks based on selected status or priority.

## How did you handle state updates for task status changes?

I used the setTasks function to update state immutably by mapping over existing tasks and returning a new array. When a task ID mayched, I created a new object with the updated status while leaving other tasks unchanged.

## What challenges did you face when implementing conditional rendering?

One challenge was ensuring the UI updated correctly based on the selected filters and task status. I also had to handle edge cases, like when no filters were applied, and make sure conditions didn't unintentionally hide all tasks.