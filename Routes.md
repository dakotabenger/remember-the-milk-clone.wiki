|Verb | Path	|Description|
|------|--------|------------|
|Tasks		
|POST	|/tasks/	|Create new tasks|
|DELETE	|/tasks/	|Delete all tasks|
|DELETE	|/tasks/1	|Delete a specific task|
|PATCH	|/tasks/1	|Update specified task|
|POST	|/tasks/1/lists/2|	Assign tasks 1 to list with id 2|
|PUT	|/tasks/1	|Default to original task|
|GET	|/task/1	|Share specified task|
|GET	|/tasks/	|Share all tasks|
|GET	|/tasks/	|View all tasks|
|GET	|/task/1	|View a specific task|
|Lists		
|POST	|/lists/	|Create new lists|
|DELETE	|/lists/	|Delete all lists|
|PATCH   |/lists/1	|Update specified list|
|GET	|/lists/1/templates	|View specified list templates|
|GET	|/lists/	|View all lists|
|List Summary		|
|GET	|/lists/1/time	|View the time summary for specified list|
|GET	|/lists/1/tasks	|View the number of tasks for the specified list|
|GET	|/lists/1/tasks/1/completed	|View the number of tasks completed for the specified list|
|Search		|
|GET	|/search/tasks/1	|Search for specified tasks|
|GET	|/search/lists/1	|Search for specified lists|
|Subtasks		|
|POST	|/tasks/1/subtasks/2	|Create new subtask for specified task|
|DELETE	|/tasks/1/subtasks/2	|Delete subtasks for specified task|
|PATCH	|/task/1/subtasks/2	|Update subtasks for specified task|
|GET	|/task/1/subtasks/2	|View subtasks for specified task|
