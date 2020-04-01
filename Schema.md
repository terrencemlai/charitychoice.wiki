## `projects`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `title`  | string  | not null |
| `description`  | text  | not null |
| `about_students`  | text  | not null  |
| `item_list_id`  | integer  | not null, foreign key  |
| `teacher_id`  | integer  | not null, foreign key  |
| `goal`  | float  | not null  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* index on `item_list_id`, `teacher_id`
* `item_list_id` references `itemlists`
* `teacher_id` references `teachers`