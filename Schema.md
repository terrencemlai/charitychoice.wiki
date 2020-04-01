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
* additional associations with `schools` (through `:teachers`), `donations`, `comments`, `favorites`

## `teachers`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `honorific`  | string  | not null |
| `first_name`  | string  | not null |
| `last_name`  | string  | not null  |
| `email`  | string  | not null |
| `city`  | string  | not null, foreign key  |
| `state`  | string  | not null  |
| `school_id`  | integer  | not null, foreign key  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* index on `email, unique: true`
* index on `school_id`
* `school_id` references `schools`
* additional associations with `comments`