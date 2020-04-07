## `projects`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `title`  | string  | not null |
| `description`  | text  | not null |
| `about_students`  | text  | not null  |
| `teacher_id`  | integer  | not null, foreign key  |
| `goal`  | float  | not null  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* index on `teacher_id`
* `teacher_id` references `teachers`
* additional associations with `schools` (through `:teachers`), `donations`, `itemizations`, `categories`, `comments`, `favorites`

## `users`
Note: There are two kinds of user records: donors and teachers.  Donors do not need to create a full account (i.e. with personal information and password) to donate or subscribe to a project's updates, but an e-mail address is required.  Teachers must complete a formal signup process with additional required information.  The `users` table keeps record of all users and e-mail addresses while indicating whether the user is a teacher.  In parallel, the `teachers` table records additional information for teacher accounts.
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `email`  | string  | not null, indexed |
| `is_teacher`  | boolean  | not null |
| `teacher_id`  | integer  | not null for teachers, foreign key  |
| `password_digest`  | string  | not null for teachers, indexed |
| `session_token`  | string  | not null, indexed  |
| `display_name`  | string  | not null |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* index on `email, unique: true`
* index on `teacher_id, unique: true`
* index on `session_token, unique: true`
* index on `password_digest`
* `teacher_id` references `teachers`
* additional associations with `comments`

## `teachers`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `full_name`  | string  | not null |
| `display_name`  | string  | not null  |
| `school_id`  | integer  | not null, foreign key  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* `school_id` references `schools`
* additional associations with `comments`, `users`

## `donations`
_Reminder: Visitors do not have to create an account to make a donation, only e-mail.  The name and location information can be different for each donation.  Therefore, join tables will not be necessary._
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `display_name`  | string  | not null |
| `relationship`  | string  | null |
| `user_id`  | string  | not null |
| `city`  | string  | null |
| `state`  | string  | not null  |
| `comment`  | string  | null  |
| `project_id`  | integer  | not null, foreign key  |
| `donation_amount` | float | not null |
| `anonymous` | boolean | not null |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* index on `project_id`
* `project_id` references `projects`
* additional associations with `comments`

## `schools`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `name`  | string  | not null |
| `city`  | string  | not null |
| `state`  | string  | not null  |
| `zip`  | string  | not null  |
| `latitude` | float | not null |
| `longitude` | float | not null |
| `grade_range`  | string  | not null |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* additional associations with `projects`, `teachers`
* Note: `zip` saved as string to avoid issues with leading zeros (e.g. MA zip codes)
index on `project_id`

## `categoryassociations`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `project_id`  | integer  | not null, foreign key |
| `category_id`  | integer  | not null, foreign key |
* `id` automatically generated but won't be used
* `project_id` references `projects`
* `category_id` references `categories`

## `categories`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key |
| `category`  | string  | not null |
* additional associations with `categoryassociations`, `projects` (through :categoryassociations)

## `itemizations`
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `project_id`  | integer  | not null, foreign key |
| `description`  | string  | not null |
| `cost` | float | not null |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* `id` automatically generated but won't be used
* `project_id` references `projects`

## `favorites`
_Reminder: Visitors do not have to create an account to favorite a project, only e-mail._
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `project_id`  | integer  | not null, foreign key |
| `user_id`  | string  | not null, foreign key |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* `id` automatically generated but won't be used
* `project_id` references `projects`

## `responses`
_Reminder: Only teachers can submit responses to donations on project activity timelines._
| column  | type | details |
| :--- | :---: | :---|
| `id`  | integer  | not null, primary key  |
| `donation_id`  | integer  | not null, foreign key |
| `teacher_id`  | integer  | not null, foreign key |
| `body`  | string  | not null |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
* `donation_id` references `donations`
* `teacher_id` references `teachers`